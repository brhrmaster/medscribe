# MedScribe GPU Integration - Technical Implementation Guide

**Version:** 1.0  
**Last Updated:** November 28, 2025  
**Audience:** ML Engineers, DevOps Engineers, Backend Developers

---

## Table of Contents

1. [Architecture Deep Dive](#1-architecture-deep-dive)
2. [Code Implementation](#2-code-implementation)
3. [Docker & Container Configuration](#3-docker--container-configuration)
4. [Kubernetes Deployment](#4-kubernetes-deployment)
5. [Monitoring & Observability](#5-monitoring--observability)
6. [Performance Tuning](#6-performance-tuning)
7. [Troubleshooting Guide](#7-troubleshooting-guide)

---

## 1. Architecture Deep Dive

### 1.1 Current Pipeline Flow (CPU-Only)

```
┌─────────────────────────────────────────────────────────────────┐
│                     CELERY WORKER (CPU)                          │
│                                                                   │
│  1. Download PDF from S3           [I/O Bound]                   │
│  2. Rasterize PDF → Images         [CPU Bound]                   │
│  3. Preprocess (OpenCV)            [CPU Bound]                   │
│  4. OCR Tesseract                  [CPU Bound]                   │
│  5. HTR TrOCR ONNX                 [CPU Bound - SLOW! 10s/page]  │
│  6. Field Extraction               [CPU Bound]                   │
│  7. Save to PostgreSQL             [I/O Bound]                   │
│                                                                   │
│  Total Time: 15-20 seconds/page                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Bottleneck:** Step 5 (HTR) takes 10+ seconds per page on CPU.

### 1.2 Proposed Pipeline Flow (GPU-Accelerated)

```
┌─────────────────────────────────────────────────────────────────┐
│                  CELERY WORKER (CPU + GPU)                       │
│                                                                   │
│  1. Download PDF from S3           [I/O Bound - CPU]             │
│  2. Rasterize PDF → Images         [CPU Bound - CPU]             │
│  3. Preprocess (OpenCV)            [CPU Bound - CPU]             │
│  4. OCR Tesseract                  [CPU Bound - CPU]             │
│  5. HTR TrOCR PyTorch              [GPU Bound - 0.8s/page] ★     │
│     ├─ Encoder (Vision)            [GPU - 0.3s]                  │
│     └─ Decoder (Text Generation)   [GPU - 0.5s]                  │
│  6. Field Extraction               [CPU Bound - CPU]             │
│  7. Save to PostgreSQL             [I/O Bound - CPU]             │
│                                                                   │
│  Total Time: 5-8 seconds/page (2.5x faster)                      │
└─────────────────────────────────────────────────────────────────┘
```

**Optimization:** Step 5 now takes <1 second per page on GPU (10-15x speedup).

### 1.3 Hybrid CPU/GPU Architecture

```
                    ┌──────────────┐
                    │  RabbitMQ    │
                    │   Broker     │
                    └───────┬──────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
    ┌──────────────┐              ┌──────────────┐
    │ CPU Queue    │              │ GPU Queue    │
    │ (printed-    │              │ (handwritten │
    │  only docs)  │              │  docs)       │
    └──────┬───────┘              └──────┬───────┘
           │                             │
           ▼                             ▼
    ┌──────────────┐              ┌──────────────┐
    │ CPU Workers  │              │ GPU Workers  │
    │ (t3.medium)  │              │ (g4dn.xlarge)│
    │              │              │              │
    │ - Fast start │              │ - Slower     │
    │ - Cheap      │              │   start      │
    │ - No HTR     │              │ - Expensive  │
    │ - 15s/page   │              │ - HTR enabled│
    │              │              │ - 6s/page    │
    └──────┬───────┘              └──────┬───────┘
           │                             │
           └─────────────┬───────────────┘
                         ▼
                  ┌──────────────┐
                  │ PostgreSQL   │
                  └──────────────┘
```

**Smart Routing Logic:**
- Documents with handwriting → GPU queue
- Printed-only documents → CPU queue (cheaper)
- Automatic classification (ML model or user input)

---

## 2. Code Implementation

### 2.1 GPU-Enabled HTR Module

**File:** `apps/doc-worker/src/pipeline/htr_handwritten_gpu.py`

```python
"""
GPU-accelerated Handwritten Text Recognition using TrOCR.
Production-ready implementation with error handling, batch processing, and monitoring.
"""

import logging
import time
import torch
from typing import List, Tuple, Optional
from PIL import Image
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from prometheus_client import Histogram, Counter, Gauge
import os

logger = logging.getLogger(__name__)

# Prometheus metrics
gpu_inference_time = Histogram(
    'htr_gpu_inference_seconds',
    'GPU inference time for HTR',
    buckets=[0.1, 0.3, 0.5, 1.0, 2.0, 5.0]
)
gpu_memory_usage = Gauge(
    'htr_gpu_memory_bytes',
    'GPU memory usage in bytes'
)
gpu_batch_size = Histogram(
    'htr_batch_size',
    'Number of pages processed in batch',
    buckets=[1, 2, 5, 10, 20, 50]
)
htr_errors = Counter(
    'htr_errors_total',
    'Total HTR processing errors'
)

# Global model cache (loaded once per worker process)
_model: Optional[VisionEncoderDecoderModel] = None
_processor: Optional[TrOCRProcessor] = None
_device: Optional[torch.device] = None
_model_name = "microsoft/trocr-large-handwritten"


def initialize_gpu_model(force_cpu: bool = False):
    """
    Initialize TrOCR model on GPU with lazy loading.
    
    Args:
        force_cpu: Force CPU mode even if GPU is available (for testing)
    """
    global _model, _processor, _device
    
    if _model is not None:
        logger.info("Model already initialized, skipping")
        return
    
    start_time = time.time()
    
    # Detect GPU availability
    if torch.cuda.is_available() and not force_cpu:
        _device = torch.device("cuda")
        gpu_name = torch.cuda.get_device_name(0)
        gpu_memory = torch.cuda.get_device_properties(0).total_memory / 1e9
        logger.info(f"✓ GPU detected: {gpu_name} ({gpu_memory:.1f} GB)")
        
        # Set GPU memory management
        torch.cuda.empty_cache()
        torch.backends.cudnn.benchmark = True  # Optimize for fixed input sizes
    else:
        _device = torch.device("cpu")
        logger.warning("⚠ No GPU available, using CPU (inference will be slow)")
    
    # Load processor (lightweight, CPU-only)
    logger.info(f"Loading TrOCR processor: {_model_name}")
    _processor = TrOCRProcessor.from_pretrained(_model_name)
    
    # Load model and move to device
    logger.info(f"Loading TrOCR model: {_model_name}")
    _model = VisionEncoderDecoderModel.from_pretrained(_model_name)
    _model.to(_device)
    _model.eval()  # Set to evaluation mode (disables dropout, etc.)
    
    # Enable half-precision (FP16) for faster inference on compatible GPUs
    if _device.type == "cuda" and torch.cuda.get_device_capability()[0] >= 7:
        logger.info("✓ Enabling FP16 (half-precision) for faster inference")
        _model = _model.half()
    
    elapsed = time.time() - start_time
    logger.info(f"✓ Model loaded successfully in {elapsed:.2f}s")


def get_gpu_memory_usage() -> float:
    """
    Get current GPU memory usage in bytes.
    
    Returns:
        Memory usage in bytes, or 0 if GPU not available
    """
    if torch.cuda.is_available():
        return torch.cuda.memory_allocated(0)
    return 0.0


def clear_gpu_cache():
    """
    Clear GPU cache to free memory.
    Call after processing each document to prevent OOM errors.
    """
    if torch.cuda.is_available():
        torch.cuda.empty_cache()
        logger.debug("GPU cache cleared")


@gpu_inference_time.time()
def htr_handwritten_gpu_batch(
    images: List[Image.Image],
    max_length: int = 256,
    num_beams: int = 5
) -> List[Tuple[str, float]]:
    """
    Extract handwritten text from multiple images using GPU batch inference.
    
    Args:
        images: List of PIL Images (pages to process together)
        max_length: Maximum sequence length for generation
        num_beams: Beam search size (higher = better quality, slower)
        
    Returns:
        List of tuples (extracted_text, confidence_score) for each image
        
    Raises:
        RuntimeError: If GPU OOM or CUDA error occurs
    """
    if not images:
        return []
    
    # Initialize model (lazy loading)
    if _model is None:
        initialize_gpu_model()
    
    # Record batch size metric
    gpu_batch_size.observe(len(images))
    
    try:
        # Track GPU memory before inference
        mem_before = get_gpu_memory_usage()
        gpu_memory_usage.set(mem_before)
        
        # Preprocess images (resize, normalize, tensorize)
        pixel_values = _processor(
            images=images,
            return_tensors="pt"
        ).pixel_values
        
        # Move to GPU (if available)
        pixel_values = pixel_values.to(_device)
        
        # Convert to half-precision if model is in FP16
        if next(_model.parameters()).dtype == torch.float16:
            pixel_values = pixel_values.half()
        
        # Run inference (no gradient computation)
        with torch.no_grad():
            generated_ids = _model.generate(
                pixel_values,
                max_length=max_length,
                num_beams=num_beams,
                early_stopping=True,
                output_scores=True,
                return_dict_in_generate=True
            )
        
        # Decode generated token IDs to text
        texts = _processor.batch_decode(
            generated_ids.sequences,
            skip_special_tokens=True
        )
        
        # Calculate confidence scores from generation scores
        confidences = calculate_confidence_scores(generated_ids)
        
        # Track GPU memory after inference
        mem_after = get_gpu_memory_usage()
        mem_delta = (mem_after - mem_before) / 1e6  # Convert to MB
        logger.debug(f"GPU memory delta: +{mem_delta:.1f} MB")
        
        # Clear GPU cache to prevent memory leaks
        clear_gpu_cache()
        
        # Log results
        total_chars = sum(len(t) for t in texts)
        avg_conf = sum(confidences) / len(confidences) if confidences else 0.0
        logger.info(
            f"HTR GPU batch complete: {len(images)} pages, "
            f"{total_chars} chars, avg_conf={avg_conf:.2f}"
        )
        
        return list(zip(texts, confidences))
        
    except torch.cuda.OutOfMemoryError as e:
        htr_errors.inc()
        logger.error(f"GPU OOM error: {e}")
        logger.error(f"Batch size: {len(images)}, Try reducing batch size or use CPU fallback")
        
        # Clear GPU cache and retry with smaller batch
        clear_gpu_cache()
        
        if len(images) > 1:
            # Retry with smaller batches
            logger.warning("Retrying with batch_size=1 (sequential processing)")
            results = []
            for img in images:
                result = htr_handwritten_gpu_batch([img], max_length, num_beams)
                results.extend(result)
            return results
        else:
            # Cannot reduce batch size further, raise error
            raise RuntimeError(f"GPU OOM error even with batch_size=1: {e}")
            
    except Exception as e:
        htr_errors.inc()
        logger.error(f"Error in GPU HTR: {e}", exc_info=True)
        # Return empty results instead of crashing
        return [("", 0.0)] * len(images)


def calculate_confidence_scores(generated_output) -> List[float]:
    """
    Calculate confidence scores from generation outputs.
    
    Args:
        generated_output: Output from model.generate() with return_dict_in_generate=True
        
    Returns:
        List of confidence scores (0.0-1.0) for each sequence
    """
    try:
        # Extract scores (logits) from generation output
        if hasattr(generated_output, 'scores') and generated_output.scores:
            # Scores is a tuple of tensors, one per generation step
            # Shape: (batch_size, vocab_size)
            
            # Calculate average log probability across all tokens
            confidences = []
            sequences = generated_output.sequences
            
            for i in range(sequences.size(0)):
                # Get token probabilities for this sequence
                token_probs = []
                for step_scores in generated_output.scores:
                    # Apply softmax to get probabilities
                    probs = torch.nn.functional.softmax(step_scores[i], dim=-1)
                    # Get probability of selected token
                    token_id = sequences[i, len(token_probs) + 1]  # +1 for BOS token
                    if token_id < probs.size(0):
                        token_prob = probs[token_id].item()
                        token_probs.append(token_prob)
                
                # Average probability as confidence score
                avg_prob = sum(token_probs) / len(token_probs) if token_probs else 0.5
                confidences.append(avg_prob)
            
            return confidences
        else:
            # Fallback: Return default confidence
            batch_size = generated_output.sequences.size(0)
            return [0.85] * batch_size
            
    except Exception as e:
        logger.warning(f"Could not calculate confidence scores: {e}")
        # Return default confidence
        batch_size = generated_output.sequences.size(0)
        return [0.85] * batch_size


def htr_handwritten(img: Image.Image) -> Tuple[str, float]:
    """
    Backward-compatible wrapper for single-image inference.
    
    Args:
        img: Single PIL Image
        
    Returns:
        Tuple (extracted_text, confidence_score)
    """
    results = htr_handwritten_gpu_batch([img])
    return results[0] if results else ("", 0.0)


# CPU fallback function (when GPU is unavailable)
def htr_handwritten_cpu_fallback(img: Image.Image) -> Tuple[str, float]:
    """
    CPU-based fallback using ONNX (slower but always available).
    This is the existing implementation.
    """
    from .htr_handwritten import htr_handwritten as htr_cpu
    logger.warning("Using CPU fallback for HTR (slow)")
    return htr_cpu(img)


# Health check function
def gpu_health_check() -> dict:
    """
    Check GPU health and return status information.
    
    Returns:
        Dict with GPU status information
    """
    status = {
        "gpu_available": torch.cuda.is_available(),
        "model_loaded": _model is not None,
    }
    
    if torch.cuda.is_available():
        status["gpu_name"] = torch.cuda.get_device_name(0)
        status["gpu_memory_total"] = torch.cuda.get_device_properties(0).total_memory
        status["gpu_memory_allocated"] = torch.cuda.memory_allocated(0)
        status["gpu_memory_reserved"] = torch.cuda.memory_reserved(0)
        status["cuda_version"] = torch.version.cuda
    
    return status
```

### 2.2 Modified Worker Task (Batch Processing)

**File:** `apps/doc-worker/src/worker.py` (modification)

```python
# Add import at top of file
from .pipeline.htr_handwritten_gpu import htr_handwritten_gpu_batch, clear_gpu_cache

# Modify the process_document task to use batch processing
@celery_app.task(name='process_document', bind=True, max_retries=3, default_retry_delay=60)
def process_document(self, message: dict):
    """
    Task principal para processar um documento (GPU-optimized).
    """
    document_id = message.get('document_id')
    tenant = message.get('tenant')
    object_key = message.get('object_key')
    sha256 = message.get('sha256')
    
    start_time = time.time()
    logger.info(f"Iniciando processamento: {document_id}")
    
    try:
        # ... (existing initialization code) ...
        
        # 1. Download and rasterize (unchanged)
        images = []
        if file_type == 'image':
            img = file_loader.download_image(object_key)
            images = [img]
        else:
            pdf_data = file_loader.download_pdf(object_key)
            images = rasterizer.pdf_to_images(pdf_data)
        
        # 2. Preprocess all pages (can be parallelized)
        logger.info(f"Preprocessing {len(images)} pages")
        processed_images = [preprocess_image(img) for img in images]
        
        # 3. OCR printed text (sequential, Tesseract is CPU-only)
        logger.info(f"Running OCR on {len(processed_images)} pages")
        ocr_results = []
        for i, img in enumerate(processed_images, 1):
            text, conf = ocr_printed(img)
            ocr_results.append((text, conf))
            logger.debug(f"OCR page {i}: {len(text)} chars, conf={conf:.2f}")
        
        # 4. HTR handwritten text (BATCH PROCESSING on GPU) ★ KEY CHANGE
        htr_results = []
        if settings.htr_onnx_enable:
            logger.info(f"Running HTR on {len(processed_images)} pages (GPU batch)")
            try:
                # Process all pages in a single GPU batch for efficiency
                htr_results = htr_handwritten_gpu_batch(processed_images)
                logger.info(f"HTR batch complete: {len(htr_results)} pages")
            except Exception as e:
                logger.error(f"HTR batch failed: {e}, using empty results")
                htr_results = [("", 0.0)] * len(processed_images)
            finally:
                # Always clear GPU cache after processing document
                clear_gpu_cache()
        else:
            logger.debug("HTR disabled, skipping")
            htr_results = [("", 0.0)] * len(processed_images)
        
        # 5. Combine results and extract fields
        all_fields = []
        for page_num, ((ocr_text, ocr_conf), (htr_text, htr_conf)) in enumerate(
            zip(ocr_results, htr_results), start=1
        ):
            # Combine OCR and HTR text
            combined_text = f"{ocr_text}\n{htr_text}".strip()
            combined_conf = max(ocr_conf, htr_conf) if htr_conf > 0 else ocr_conf
            
            logger.info(
                f"Page {page_num}: {len(combined_text)} chars, "
                f"OCR_conf={ocr_conf:.2f}, HTR_conf={htr_conf:.2f}"
            )
            
            # Extract structured fields
            fields = field_mapper.extract_fields(
                combined_text,
                page=page_num,
                confidence=combined_conf
            )
            
            if fields:
                logger.info(f"Page {page_num}: Extracted {len(fields)} fields")
                for field in fields:
                    logger.debug(f"  - {field.field_name}: {field.field_value}")
            
            all_fields.extend(fields)
        
        # ... (rest of existing code: persist to DB, update status, etc.) ...
        
    except Exception as e:
        logger.error(f"Erro ao processar documento {document_id}: {e}", exc_info=True)
        # ... (existing error handling) ...
```

### 2.3 Smart Queue Routing

**File:** `apps/upload-api/src/main.py` (modification)

```python
# Add route selection logic based on document characteristics
def determine_queue(file_content: bytes, content_type: str) -> str:
    """
    Determine which queue to route the document to (CPU or GPU).
    
    Args:
        file_content: File bytes
        content_type: MIME type
        
    Returns:
        Queue name ("cpu_documents" or "gpu_documents")
    """
    # Strategy 1: Use ML classifier (if available)
    # has_handwriting = handwriting_classifier.predict(file_content)
    
    # Strategy 2: Let user specify (form field)
    # has_handwriting = request.form.get("has_handwriting", True)
    
    # Strategy 3: Always use GPU (simplest)
    # return "gpu_documents"
    
    # Strategy 4: Route by file size (small files → CPU, large → GPU for batch efficiency)
    file_size_mb = len(file_content) / 1e6
    if file_size_mb < 1.0:
        return "cpu_documents"  # Small files, CPU is faster (no cold start)
    else:
        return "gpu_documents"  # Large files benefit from GPU batch processing

# Modify upload endpoint
@app.post("/upload")
async def upload_document(file: UploadFile):
    # ... (existing upload logic) ...
    
    # Determine queue
    queue_name = determine_queue(file_content, file.content_type)
    logger.info(f"Routing document {document_id} to queue: {queue_name}")
    
    # Publish to appropriate queue
    message = {
        "document_id": document_id,
        "tenant": tenant,
        "object_key": object_key,
        "sha256": file_hash,
        "content_type": file.content_type,
        "queue": queue_name  # Include queue name in message
    }
    
    mq_publisher.publish(message, queue=queue_name)
    
    # ... (return response) ...
```

---

## 3. Docker & Container Configuration

### 3.1 GPU-Enabled Dockerfile

**File:** `apps/doc-worker/Dockerfile.gpu`

```dockerfile
# Base image with CUDA support
FROM nvidia/cuda:12.1.0-runtime-ubuntu22.04

# Prevent interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Install Python 3.12
RUN apt-get update && apt-get install -y \
    software-properties-common \
    && add-apt-repository ppa:deadsnakes/ppa \
    && apt-get update \
    && apt-get install -y \
        python3.12 \
        python3.12-dev \
        python3-pip \
    && update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 1 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install system dependencies (Tesseract, Poppler, OpenCV)
RUN apt-get update && apt-get install -y --no-install-recommends \
    tesseract-ocr \
    tesseract-ocr-por \
    tesseract-ocr-eng \
    poppler-utils \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Upgrade pip
RUN python3 -m pip install --upgrade pip

# Install PyTorch with CUDA support (separate for caching)
RUN pip install --no-cache-dir \
    torch==2.1.2 \
    torchvision==0.16.2 \
    --index-url https://download.pytorch.org/whl/cu121

# Copy requirements and install Python dependencies
COPY requirements-gpu.txt .
RUN pip install --no-cache-dir -r requirements-gpu.txt

# Copy application code
COPY src/ ./src/

# Download TrOCR model at build time (optional, for faster cold starts)
# RUN python3 -c "from transformers import TrOCRProcessor, VisionEncoderDecoderModel; \
#     TrOCRProcessor.from_pretrained('microsoft/trocr-large-handwritten'); \
#     VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-large-handwritten')"

# Environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app \
    TESSDATA_PREFIX=/usr/share/tesseract-ocr/5/tessdata \
    CUDA_VISIBLE_DEVICES=0 \
    TORCH_HOME=/app/.cache/torch

# Health check (verify GPU is accessible)
HEALTHCHECK --interval=60s --timeout=10s --retries=3 \
    CMD python3 -c "import torch; assert torch.cuda.is_available(), 'GPU not available'" || exit 1

# Run Celery worker
CMD ["celery", "-A", "src.worker", "worker", \
     "--loglevel=info", \
     "--concurrency=2", \
     "--max-tasks-per-child=20", \
     "-Q", "gpu_documents"]
```

### 3.2 Requirements File (GPU)

**File:** `apps/doc-worker/requirements-gpu.txt`

```txt
# Existing CPU dependencies
celery[rabbitmq]==5.3.4
pydantic==2.5.3
pydantic-settings==2.1.0
orjson==3.11.4
pillow>=10.2.0
numpy>=1.26.4,<3.0.0
opencv-python-headless>=4.9.0.80
pymupdf==1.23.8
pdf2image==1.16.3
pytesseract==0.3.10
asyncpg>=0.29.0,<0.31.0
sqlalchemy==2.0.25
alembic==1.13.1
tenacity>=8.2.3,<10.0.0
python-dotenv==1.0.0
boto3==1.34.0

# GPU-specific dependencies (PyTorch with CUDA)
# torch and torchvision installed separately in Dockerfile
transformers==4.57.1
accelerate==0.25.0
sentencepiece>=0.1.99

# Monitoring
prometheus-client==0.19.0

# Testing dependencies
pytest>=9.0.0
pytest-asyncio>=1.3.0
pytest-cov>=7.0.0
pytest-mock>=3.12.0
```

### 3.3 Build and Push Script

**File:** `build-and-push-gpu.sh`

```bash
#!/bin/bash
set -e

# Configuration
IMAGE_NAME="doc-worker-gpu"
VERSION="1.0.0-gpu"
REGISTRY="<YOUR_REGISTRY>"  # e.g., 123456789.dkr.ecr.us-east-1.amazonaws.com

# Build multi-arch image (optional, for ARM64 support)
docker buildx build \
    --platform linux/amd64 \
    --file apps/doc-worker/Dockerfile.gpu \
    --tag ${REGISTRY}/${IMAGE_NAME}:${VERSION} \
    --tag ${REGISTRY}/${IMAGE_NAME}:latest-gpu \
    --push \
    apps/doc-worker

echo "✓ Image pushed: ${REGISTRY}/${IMAGE_NAME}:${VERSION}"
```

---

## 4. Kubernetes Deployment

### 4.1 GPU Node Pool Setup (AWS EKS)

```bash
# Create GPU node group with spot instances
eksctl create nodegroup \
    --cluster medscribe-prod \
    --name gpu-workers \
    --node-type g4dn.xlarge \
    --nodes 1 \
    --nodes-min 0 \
    --nodes-max 10 \
    --spot \
    --instance-types g4dn.xlarge \
    --managed \
    --asg-access \
    --node-labels "workload=gpu,node-type=gpu-worker" \
    --node-taints "nvidia.com/gpu=present:NoSchedule"

# Install NVIDIA device plugin
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.14.0/nvidia-device-plugin.yml

# Verify GPU nodes
kubectl get nodes -l workload=gpu
kubectl describe node <gpu-node-name> | grep nvidia.com/gpu
```

### 4.2 Helm Chart Values (GPU Workers)

**File:** `k8s-helm-doc-worker-gpu/values-prod-aws.yaml`

```yaml
# Production GPU worker configuration for AWS
image:
  repository: 123456789.dkr.ecr.us-east-1.amazonaws.com/doc-worker-gpu
  tag: "1.0.0-gpu"
  pullPolicy: IfNotPresent

replicaCount: 0  # KEDA will manage replicas

# Node selection
nodeSelector:
  workload: gpu
  node-type: gpu-worker

# Tolerate GPU taints
tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule

# Resource limits
resources:
  limits:
    nvidia.com/gpu: 1       # Request 1 GPU
    cpu: "4"
    memory: "16Gi"
  requests:
    nvidia.com/gpu: 1
    cpu: "2"
    memory: "8Gi"

# Environment variables
env:
  S3_ENDPOINT: "https://s3.us-east-1.amazonaws.com"
  S3_BUCKET: "medscribe-documents-prod"
  S3_REGION: "us-east-1"
  RABBITMQ_URI: "amqp://user:pass@rabbitmq.medscribe.svc.cluster.local:5672/"
  DATABASE_URL: "postgresql://user:pass@postgres.medscribe.svc.cluster.local:5432/medscribe"
  HTR_ONNX_ENABLE: "true"           # Enable GPU HTR
  WORKER_CONCURRENCY: "2"           # Lower concurrency for GPU (batch processing)
  CUDA_VISIBLE_DEVICES: "0"
  TORCH_HOME: "/app/.cache/torch"
  
  # Performance tuning
  RASTER_DPI: "300"
  OCR_LANGS: "por+eng"
  CONFIDENCE_THRESHOLD: "0.8"
  MODEL_VERSION: "1.0.0-gpu"

# Secrets (S3 credentials, DB password)
secrets:
  S3_ACCESS_KEY: "<BASE64_ENCODED>"
  S3_SECRET_KEY: "<BASE64_ENCODED>"
  DATABASE_URL: "<BASE64_ENCODED>"

# KEDA auto-scaling (GPU-optimized)
keda:
  enabled: true
  minReplicaCount: 0              # Scale to zero when idle
  maxReplicaCount: 10             # Max 10 GPU pods
  cooldownPeriod: 300             # 5 min cooldown (GPUs expensive)
  pollingInterval: 15             # Check queue every 15s
  queueName: "gpu_documents"
  queueLength: 100                # Trigger scale-up if queue > 100
  
# Spot instance handling
spotInstance:
  enabled: true
  # Spot interruption handler (drain queue gracefully)
  interruptionHandler:
    enabled: true
    drainTimeout: 120  # 2 minutes to finish current task

# Monitoring
monitoring:
  enabled: true
  serviceMonitor:
    enabled: true
    interval: 30s
    path: /metrics
    port: 9090

# Pod disruption budget (for graceful scaling)
podDisruptionBudget:
  enabled: true
  minAvailable: 1

# Priority class (for spot instances)
priorityClassName: "spot-worker"
```

### 4.3 KEDA ScaledObject (GPU-Aware)

**File:** `k8s-helm-doc-worker-gpu/templates/scaledobject.yaml`

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: {{ include "doc-worker-gpu.fullname" . }}
  namespace: {{ .Release.Namespace }}
spec:
  scaleTargetRef:
    name: {{ include "doc-worker-gpu.fullname" . }}
  minReplicaCount: {{ .Values.keda.minReplicaCount }}
  maxReplicaCount: {{ .Values.keda.maxReplicaCount }}
  pollingInterval: {{ .Values.keda.pollingInterval }}
  cooldownPeriod: {{ .Values.keda.cooldownPeriod }}
  
  triggers:
    # RabbitMQ queue depth trigger
    - type: rabbitmq
      metadata:
        queueName: {{ .Values.keda.queueName }}
        host: {{ .Values.env.RABBITMQ_URI }}
        mode: QueueLength
        value: "{{ .Values.keda.queueLength }}"
        activationValue: "10"  # Start scaling at 10 messages
    
    # CPU utilization trigger (backup, in case queue is empty but pods are busy)
    - type: cpu
      metricType: Utilization
      metadata:
        value: "70"  # Scale up if CPU > 70%
  
  # Advanced scaling behavior (prevent flapping)
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
          policies:
            - type: Percent
              value: 50
              periodSeconds: 60  # Scale down max 50% per minute
        scaleUp:
          stabilizationWindowSeconds: 0  # Scale up immediately
          policies:
            - type: Percent
              value: 100
              periodSeconds: 15  # Can double pods every 15s
            - type: Pods
              value: 2
              periodSeconds: 15  # Max +2 pods per 15s
```

### 4.4 Deploy Command

```bash
# Deploy GPU workers to production
helm upgrade --install doc-worker-gpu \
    ./k8s-helm-doc-worker-gpu \
    --namespace medscribe-apps \
    --create-namespace \
    --values ./k8s-helm-doc-worker-gpu/values-prod-aws.yaml \
    --wait \
    --timeout 10m

# Verify deployment
kubectl get pods -n medscribe-apps -l app=doc-worker-gpu
kubectl describe pod -n medscribe-apps -l app=doc-worker-gpu | grep nvidia.com/gpu

# Check KEDA scaling
kubectl get scaledobject -n medscribe-apps
kubectl describe scaledobject doc-worker-gpu -n medscribe-apps
```

---

## 5. Monitoring & Observability

### 5.1 Prometheus Metrics

**Custom Metrics (exposed by worker):**

```python
# File: apps/doc-worker/src/metrics.py
from prometheus_client import Counter, Histogram, Gauge, generate_latest

# Document processing metrics
docs_processed = Counter(
    'docs_processed_total',
    'Total documents processed',
    ['status', 'queue']
)
processing_time = Histogram(
    'processing_time_seconds',
    'Document processing time',
    buckets=[1, 5, 10, 30, 60, 120, 300]
)

# GPU-specific metrics
gpu_utilization = Gauge(
    'gpu_utilization_percent',
    'GPU utilization percentage'
)
gpu_memory_used = Gauge(
    'gpu_memory_used_bytes',
    'GPU memory used in bytes'
)
gpu_temperature = Gauge(
    'gpu_temperature_celsius',
    'GPU temperature in Celsius'
)
htr_batch_size = Histogram(
    'htr_batch_size',
    'HTR batch size (pages)',
    buckets=[1, 2, 5, 10, 20, 50]
)
htr_inference_time = Histogram(
    'htr_inference_seconds',
    'HTR inference time per batch'
)

# Expose metrics endpoint
@app.get("/metrics")
def metrics():
    return Response(generate_latest(), media_type="text/plain")
```

**GPU Metrics Collection (via nvidia-smi):**

```python
# File: apps/doc-worker/src/gpu_monitor.py
import subprocess
import re
from prometheus_client import Gauge

gpu_utilization = Gauge('gpu_utilization_percent', 'GPU utilization')
gpu_memory_used = Gauge('gpu_memory_used_bytes', 'GPU memory used')
gpu_temperature = Gauge('gpu_temperature_celsius', 'GPU temperature')

def update_gpu_metrics():
    """
    Update GPU metrics by querying nvidia-smi.
    Call this periodically (e.g., every 30 seconds).
    """
    try:
        # Query GPU stats
        result = subprocess.run(
            ['nvidia-smi', '--query-gpu=utilization.gpu,memory.used,temperature.gpu', '--format=csv,noheader,nounits'],
            capture_output=True,
            text=True,
            timeout=5
        )
        
        if result.returncode == 0:
            # Parse output: "75, 8192, 65\n"
            util, mem, temp = result.stdout.strip().split(',')
            
            gpu_utilization.set(float(util))
            gpu_memory_used.set(float(mem) * 1e6)  # Convert MB to bytes
            gpu_temperature.set(float(temp))
    except Exception as e:
        logger.error(f"Failed to update GPU metrics: {e}")

# Start background thread to update metrics
import threading
import time

def gpu_monitor_loop():
    while True:
        update_gpu_metrics()
        time.sleep(30)  # Update every 30 seconds

threading.Thread(target=gpu_monitor_loop, daemon=True).start()
```

### 5.2 Grafana Dashboard

**Dashboard JSON (simplified):**

```json
{
  "dashboard": {
    "title": "MedScribe GPU Workers",
    "panels": [
      {
        "title": "GPU Utilization",
        "targets": [
          {
            "expr": "gpu_utilization_percent",
            "legendFormat": "GPU {{pod}}"
          }
        ],
        "type": "graph",
        "yaxis": {"max": 100, "min": 0, "label": "%"}
      },
      {
        "title": "Documents Processed (Rate)",
        "targets": [
          {
            "expr": "rate(docs_processed_total[5m])",
            "legendFormat": "{{status}}"
          }
        ]
      },
      {
        "title": "HTR Inference Time (P95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(htr_inference_seconds_bucket[5m]))",
            "legendFormat": "P95"
          }
        ]
      },
      {
        "title": "GPU Memory Usage",
        "targets": [
          {
            "expr": "gpu_memory_used_bytes / (16 * 1024^3) * 100",
            "legendFormat": "Memory %"
          }
        ]
      },
      {
        "title": "Cost per Hour (Estimate)",
        "targets": [
          {
            "expr": "count(kube_pod_status_phase{pod=~\"doc-worker-gpu.*\", phase=\"Running\"}) * 0.158",
            "legendFormat": "Cost ($/hr)"
          }
        ]
      }
    ]
  }
}
```

### 5.3 Alerts

**Prometheus Alerting Rules:**

```yaml
groups:
  - name: gpu_workers
    interval: 30s
    rules:
      # GPU OOM alert
      - alert: GPUOutOfMemory
        expr: gpu_memory_used_bytes > (14 * 1024^3)  # 14GB of 16GB
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "GPU running out of memory"
          description: "GPU memory usage is {{ $value | humanize }}B (>87.5%)"
      
      # Low GPU utilization (wasting money)
      - alert: GPUUnderutilized
        expr: avg_over_time(gpu_utilization_percent[10m]) < 30
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "GPU is underutilized"
          description: "Average GPU utilization is {{ $value | humanize }}% over 15min"
      
      # High error rate
      - alert: HighErrorRate
        expr: rate(docs_processed_total{status="failed"}[5m]) / rate(docs_processed_total[5m]) > 0.05
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "High document processing error rate"
          description: "Error rate is {{ $value | humanizePercentage }}"
      
      # Queue backing up
      - alert: QueueBacklog
        expr: rabbitmq_queue_messages{queue="gpu_documents"} > 500
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "GPU queue is backing up"
          description: "Queue depth is {{ $value }} messages"
```

---

## 6. Performance Tuning

### 6.1 Batch Size Optimization

**Problem:** Small batches waste GPU, large batches cause OOM.

**Solution:** Dynamic batch sizing based on page size.

```python
def calculate_optimal_batch_size(images: List[Image.Image]) -> int:
    """
    Calculate optimal batch size based on image dimensions.
    """
    # Calculate total pixels
    total_pixels = sum(img.width * img.height for img in images)
    
    # Estimate GPU memory required (rough heuristic)
    # Assume 4 bytes per pixel (FP32) + model overhead
    estimated_memory = total_pixels * 4 * 3  # 3 channels (RGB)
    
    # T4 has 16GB, leave 4GB for model weights and overhead
    available_memory = 12 * 1024**3  # 12GB
    
    max_batch_size = int(available_memory / (estimated_memory / len(images)))
    
    # Clamp to reasonable range
    return max(1, min(max_batch_size, 20))

# Use in worker
optimal_batch_size = calculate_optimal_batch_size(processed_images)
for i in range(0, len(processed_images), optimal_batch_size):
    batch = processed_images[i:i+optimal_batch_size]
    results = htr_handwritten_gpu_batch(batch)
    all_htr_results.extend(results)
```

### 6.2 Model Caching & Warmup

**Problem:** Cold start takes 3-5 seconds to load model.

**Solution:** Pre-load model during container startup.

```python
# File: apps/doc-worker/src/worker.py

# Add warmup task
@celery_app.on_after_configure.connect
def setup_warmup(sender, **kwargs):
    """
    Warm up GPU model after worker starts.
    """
    logger.info("Warming up GPU model...")
    from .pipeline.htr_handwritten_gpu import initialize_gpu_model
    initialize_gpu_model()
    logger.info("GPU model warmed up successfully")
```

### 6.3 FP16 (Half-Precision) Inference

**Benefit:** 2x faster inference, 50% memory reduction.

```python
# In htr_handwritten_gpu.py, modify initialize_gpu_model()

# Enable FP16 for Ampere+ GPUs (compute capability >= 8.0)
if _device.type == "cuda":
    compute_capability = torch.cuda.get_device_capability()[0]
    if compute_capability >= 7:  # Volta/Turing/Ampere
        logger.info("✓ Enabling FP16 (half-precision) for faster inference")
        _model = _model.half()
        
        # Also enable TensorFloat32 (TF32) for matmul operations
        if compute_capability >= 8:  # Ampere+
            torch.backends.cuda.matmul.allow_tf32 = True
            torch.backends.cudnn.allow_tf32 = True
            logger.info("✓ Enabled TF32 for matrix operations")
```

---

## 7. Troubleshooting Guide

### 7.1 Common Issues

#### Issue 1: GPU Out of Memory (OOM)

**Symptoms:**
```
RuntimeError: CUDA out of memory. Tried to allocate 2.00 GiB 
(GPU 0; 15.77 GiB total capacity; 14.12 GiB already allocated)
```

**Solutions:**
1. **Reduce batch size:**
   ```python
   # In htr_handwritten_gpu.py
   MAX_BATCH_SIZE = 5  # Lower from 10 to 5
   ```

2. **Clear GPU cache more frequently:**
   ```python
   torch.cuda.empty_cache()  # After each document, not just batch
   ```

3. **Use gradient checkpointing (if fine-tuning):**
   ```python
   model.gradient_checkpointing_enable()
   ```

4. **Enable FP16 (half-precision):**
   ```python
   model = model.half()  # Already implemented above
   ```

#### Issue 2: CUDA Not Available

**Symptoms:**
```
WARNING: No GPU available, falling back to CPU
```

**Check:**
```bash
# SSH into pod
kubectl exec -it doc-worker-gpu-xxx -n medscribe-apps -- bash

# Verify NVIDIA driver
nvidia-smi

# Check CUDA version
nvcc --version

# Test PyTorch GPU
python3 -c "import torch; print(torch.cuda.is_available())"
```

**Solutions:**
- Verify NVIDIA device plugin is installed: `kubectl get ds nvidia-device-plugin-daemonset -n kube-system`
- Check node has GPU: `kubectl describe node <node-name> | grep nvidia.com/gpu`
- Ensure pod requests GPU: `kubectl describe pod <pod-name> | grep nvidia.com/gpu`

#### Issue 3: Slow Inference (No Speedup)

**Symptoms:**
- GPU inference is only 2-3x faster than CPU (expected 10-15x)

**Check:**
```python
# Add profiling
import time
start = time.time()
results = htr_handwritten_gpu_batch(images)
logger.info(f"Inference took {time.time() - start:.2f}s for {len(images)} pages")

# Check GPU utilization during inference
# Run in separate terminal:
watch -n 1 nvidia-smi
```

**Solutions:**
- **Increase batch size:** Process more pages together
- **Enable FP16:** See section 6.3
- **Check GPU is actually being used:**
  ```python
  logger.info(f"Model device: {next(model.parameters()).device}")  # Should be cuda:0
  logger.info(f"Input device: {pixel_values.device}")  # Should be cuda:0
  ```

#### Issue 4: KEDA Not Scaling

**Symptoms:**
- Queue has 200 messages but only 1 GPU pod running

**Check:**
```bash
# Check KEDA operator logs
kubectl logs -n keda deployment/keda-operator

# Check ScaledObject status
kubectl describe scaledobject doc-worker-gpu -n medscribe-apps

# Check HPA (created by KEDA)
kubectl get hpa -n medscribe-apps
kubectl describe hpa keda-hpa-doc-worker-gpu -n medscribe-apps
```

**Solutions:**
- Verify RabbitMQ credentials in KEDA trigger
- Check queue name matches (`gpu_documents`)
- Ensure node pool can scale (check AWS ASG limits)
- Review KEDA cooldown period (may be too long)

#### Issue 5: Spot Instance Interrupted

**Symptoms:**
```
Node <node-name> has been terminated by AWS
Pod doc-worker-gpu-xxx terminated with exit code 137
```

**Solutions:**
- **Implement graceful shutdown:**
  ```python
  # In worker.py
  import signal
  
  def graceful_shutdown(signum, frame):
      logger.warning("Received termination signal, draining queue...")
      celery_app.control.shutdown(timeout=120)
  
  signal.signal(signal.SIGTERM, graceful_shutdown)
  ```

- **Use AWS Node Termination Handler:**
  ```bash
  kubectl apply -f https://github.com/aws/aws-node-termination-handler/releases/download/v1.19.0/all-resources.yaml
  ```

- **Configure pod disruption budget:**
  ```yaml
  apiVersion: policy/v1
  kind: PodDisruptionBudget
  metadata:
    name: doc-worker-gpu-pdb
  spec:
    minAvailable: 1
    selector:
      matchLabels:
        app: doc-worker-gpu
  ```

---

## 8. Testing Checklist

### 8.1 Unit Tests

```bash
# Run unit tests for GPU module
cd apps/doc-worker
pytest tests/test_htr_handwritten_gpu.py -v

# Test with GPU
pytest tests/test_htr_handwritten_gpu.py::test_batch_processing -v --gpu

# Test CPU fallback
pytest tests/test_htr_handwritten_gpu.py::test_cpu_fallback -v
```

### 8.2 Integration Tests

```bash
# Deploy to staging
helm upgrade --install doc-worker-gpu ./k8s-helm-doc-worker-gpu \
    -n medscribe-staging --values values-staging.yaml

# Run end-to-end test
python integration-test/test_gpu_pipeline.py \
    --api-url https://staging.medscribe.io \
    --documents ./test-data/mixed-content/ \
    --expected-speedup 5.0
```

### 8.3 Load Testing

```bash
# Generate load (1000 documents)
python scripts/load-test.py \
    --url https://staging.medscribe.io/upload \
    --documents ./test-data/ \
    --count 1000 \
    --concurrency 50

# Monitor metrics during load test
kubectl port-forward -n medscribe-staging svc/prometheus 9090:9090
# Open browser: http://localhost:9090
```

---

## Summary

This technical implementation guide provides:

✅ **Complete code examples** for GPU-accelerated HTR  
✅ **Docker configuration** with CUDA support  
✅ **Kubernetes deployment** with KEDA auto-scaling  
✅ **Monitoring setup** with Prometheus/Grafana  
✅ **Performance tuning** techniques (batching, FP16, caching)  
✅ **Troubleshooting guide** for common issues

**Next Steps:**
1. Review code examples with team
2. Set up development environment with GPU
3. Run benchmarks (Phase 1 POC)
4. Implement changes incrementally
5. Deploy to staging for validation

**Questions?** Contact: ml-eng@medscribe.io

---

**Document Version:** 1.0  
**Last Updated:** November 28, 2025
