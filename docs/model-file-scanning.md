# Scanning model files for serialization exploits

Many model formats can run code when they are loaded. Treat a model file from an unknown source as untrusted code until it has been scanned.

## Workflow

### Step 1: Pre-Download / Quarantine Staging

**Tool:** Git LFS / HuggingFace CLI

Isolates untrusted model weights in an air-gapped/no-exec directory before any Python process calls torch.load() or pickle.load().

- **Fail when:** Any unverified external model loaded directly into memory before scanning.
- **Then:** Enforce quarantine download policy; prefer .safetensors files over .bin/.pt/.pkl.

### Step 2: Multi-Format Static Scan

**Tool:** ModelScan (Protect AI)

Inspects Pickle, PyTorch (.pt/.pth), Keras (.h5/.keras), Joblib, Dill & TensorFlow SavedModel for unsafe globals (os.system, subprocess, eval, exec).

- **Fail when:** CLI Exit Code = 1 (Vulnerabilities found) or any CRITICAL/HIGH issue.
- **Then:** Block artifact promotion; quarantine file and alert AppSec/MLSecOps.

### Step 3: Deep Pickle Bytecode & Opcode Audit

**Tool:** Fickling (Trail of Bits)

Decompiles Pickle Virtual Machine (PVM) opcodes (REDUCE, INST, OBJ, STACK_GLOBAL, BUILD) into readable Python AST without executing code.

- **Fail when:** Presence of non-whitelisted imports, obfuscated stacked pickles, or dynamic code execution.
- **Then:** Inspect decompiled AST trace; reject if arbitrary code execution opcodes exist.

### Step 4: Fast Archive & PyTorch ZIP Check

**Tool:** Picklescan

Unpacks PyTorch ZIP archives and scans embedded data.pkl streams for dangerous Python modules and suspicious globals.

- **Fail when:** Any infected file count > 0 or dangerous global import flagged.
- **Then:** Reject binary checkpoint; request clean SafeTensors weights from model author.

### Step 5: Format Conversion to SafeTensors

**Tool:** Safetensors Library

Converts verified tensor weights into zero-code, memory-mapped SafeTensors format that cannot store executable Python objects.

- **Fail when:** Model stored in production registry using legacy .pkl or .pt without weights_only=True.
- **Then:** Convert clean checkpoints to .safetensors and delete original pickle artifacts.

### Step 6: Cryptographic Signing & Provenance

**Tool:** Sigstore Model Transparency

Generates cryptographic digest & Sigstore transparency log entry binding the scanned model hash to the build identity.

- **Fail when:** Missing or invalid signature at inference container startup.
- **Then:** Verify signature in Kubernetes init-container before mounting model volume.

## File formats and their risk

| File type | Format | Code execution risk | Safe handling | Risk |
|---|---|---|---|---|
| `.pkl / .pickle / .dill` | Python Pickle / Scikit-Learn | YES (Direct RCE) | Never unpickle untrusted files; migrate to ONNX or SafeTensors. | Critical |
| `.pt / .pth / .bin` | PyTorch Checkpoint | YES (Direct RCE) | Always enforce torch.load(..., weights_only=True) or convert to .safetensors. | Critical |
| `.joblib` | Scikit-Learn / Joblib | YES (Direct RCE) | Scan with ModelScan; avoid loading external .joblib files. | Critical |
| `.h5 / .keras` | Keras / TensorFlow HDF5 | YES (Lambda Layer RCE) | Load with safe_mode=True in Keras 3; inspect layers before loading. | High |
| `.pb (SavedModel)` | TensorFlow SavedModel | YES (Unsafe Ops) | Audit graph operations against allowlist; run in sandboxed runtime. | High |
| `.onnx` | Open Neural Network Exchange | LOW (Path/External Data) | Validate external_data relative paths to prevent path traversal. | Low |
| `.safetensors` | Hugging Face SafeTensors | NO (Memory-Safe) | Default recommended format for storing and distributing model weights. | Low |

Commands and flags change between versions. Follow each tool’s own documentation for installation and usage.
