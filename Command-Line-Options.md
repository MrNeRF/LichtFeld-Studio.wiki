### Command-Line Options

#### Required
- `-d, --data-path [PATH]` - Path to training data with COLMAP reconstruction

#### Training Configuration
- `-o, --output-path [PATH]` - Output directory (default: `./output`)
- `-i, --iter [NUM]` - Training iterations (default: 30000)
- `-r, --resize_factor [NUM]` - Image resolution factor (default: 1)
- `--strategy [mcmc|default]` - Optimization strategy (default: `mcmc`)
- `--max-cap [NUM]` - Maximum Gaussians for MCMC (default: 1000000)

#### Evaluation
- `--eval` - Enable evaluation during training
- `--save-eval-images` - Save evaluation images
- `--test-every [NUM]` - Test/validation split ratio (default: 8)

#### Visualization
- `--headless` - Run without GUI (terminal-only mode)

#### Advanced Options
- `--bilateral-grid` - Enable appearance modeling
- `--steps-scaler [NUM]` - Scale training steps for multiple checkpoints
- See `--help` for complete list of options
