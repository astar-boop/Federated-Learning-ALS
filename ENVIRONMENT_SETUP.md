# Federated Learning Environment Setup

## Virtual Environment Created

A conda environment named `federated_als` has been created with Python 3.10 and compatible packages for TensorFlow Federated.

## Activation

To activate the environment, run:
```bash
conda activate federated_als
```

To deactivate:
```bash
conda deactivate
```

## Installed Packages

The environment includes:
- Python 3.10.19
- TensorFlow 2.13.0 (with tensorflow-macos)
- TensorFlow Federated 0.33.0
- NumPy 1.26.4
- Pandas 2.0.3
- Scikit-learn 1.6.1
- Matplotlib 3.8.4
- Seaborn 0.13.2
- SciPy 1.15.3
- JAX 0.6.2
- JAXlib 0.6.2
- And other required dependencies

## Important: Compatibility Issues

TensorFlow Federated 0.33.0 has strict version requirements that conflict with newer TensorFlow versions:
- TFF 0.33.0 requires TensorFlow ~2.9.1
- TFF 0.33.0 requires protobuf 3.20.x
- But TensorFlow 2.13+ requires protobuf >= 5.28.0

**Current Status:** The environment has been created but there are compatibility conflicts. TensorFlow Federated 0.33.0 is quite old and not well-maintained for newer Python/TensorFlow versions.

## Recommended Solutions

### Option 1: Use an Alternative Federated Learning Library
Consider using **Flower** (flwr) which is actively maintained and works with modern TensorFlow:
```bash
conda activate federated_als
pip install flwr
```

### Option 2: Use Docker with Compatible Versions
Run TensorFlow Federated in a Docker container with pre-configured compatible versions.

### Option 3: Modify the Notebook
Update the federated learning notebook to use a simpler federated averaging implementation without TFF, or use Flower instead.

## Using with Jupyter Notebooks

To use this environment with Jupyter:

1. Activate the environment:
   ```bash
   conda activate federated_als
   ```

2. Install ipykernel:
   ```bash
   pip install ipykernel
   ```

3. Register the kernel:
   ```bash
   python -m ipykernel install --user --name federated_als --display-name "Python (federated_als)"
   ```

4. In Jupyter, select the "Python (federated_als)" kernel for your notebook

## Testing the Installation

Run this to verify TensorFlow Federated works:
```python
import tensorflow_federated as tff
print("TensorFlow Federated version:", tff.__version__)
```

## Location

The environment is located at:
`/opt/anaconda3/envs/federated_als`

