# mlbook_code
Code for Book on Application of ML in different industries

# How to Use

## Hardware pre-requisites

A laptop/desktop or a connection to a server with Linux/MacOS/Windows installed. Some of the exercises also require a GPU to run. I will add a note on the specific chapter if it requires a GPU to run.

I have tested the code in this repository with a Desktop with the following configuration:
1. Ubuntu (Linux) 24 installed.
2. At least 1 TB of free NVMe disk. This allows for faster loading of larger datasets.
2. Intel i9 CPU
3. NVidia GTX 3090ti

Most of the exercises you can also do on a cloud-based service, giving you access to a GPU. MacBook Pro also comes with an integrated GPU and Neural Engine which could also be used. Feel free to update the exercise / code based on your machine and send in a PR.

## Software Prerequisite

1. Install [UV](https://github.com/astral-sh/uv), a rust-based [python](https://www.python.org/) project manager.

## Notebooks for chapters

1. Go to the corresponding chapter directory
2. run the following command: `uv run --with jupyter jupyter lab`
3. The jupyter lab should pop up in your default browser, generally with the address `http://localhost:8888/lab`