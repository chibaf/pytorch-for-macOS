# pytorch-for-macos

Accelerated PyTorch training on Mac - Metal - Apple Developer  
https://developer.apple.com/metal/pytorch/

bash  
python3 -c "import torch; print('PyTorch:', torch.__version__); print('MPS available:', torch.backends.mps.is_available()); x = torch.ones(1, device='mps'); print(x)"
