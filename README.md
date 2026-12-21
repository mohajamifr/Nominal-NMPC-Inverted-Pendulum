# Inverted Pendulum Swing-Up with Nonlinear MPC

How can a cart swing one or two hanging pendulums upright and keep them balanced when the only control input is a horizontal force on the cart?

These simulations use nonlinear model predictive control (NMPC) for both swing-up and balancing. The controller also aims to return the cart to the center of the track.

| [Single pendulum](ip_nmpc.ipynb) | [Double pendulum](dip_nmpc.ipynb) |
| --- | --- |
| ![Cart swinging one pendulum upright](animations/ip_nmpc.gif) | ![Cart swinging both links upright](animations/dip_nmpc.gif) |

## How it works

Every 0.05 seconds, the controller predicts the next 2 seconds of motion. It chooses a sequence of forces that raises the pendulums while penalizing cart displacement and control effort. The optimization limits force to ±3 N and predicted cart position to ±0.25 m.

The cart applies the first force, then the controller repeats the calculation using the updated state. Each notebook plots the motion and control force and displays an interactive animation.

## Run the simulations

From the repository folder, install the Python dependencies and start JupyterLab.

```bash
python -m pip install jupyterlab ipykernel numpy casadi matplotlib tqdm
python -m jupyterlab
```

Open `ip_nmpc.ipynb` for the single pendulum or `dip_nmpc.ipynb` for the double pendulum. Select **Run → Run All Cells**.
