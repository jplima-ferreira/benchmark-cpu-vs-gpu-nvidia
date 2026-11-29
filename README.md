# Benchmark de Computação Paralela: CPU vs. GPU NVIDIA

Projeto prático desenvolvido durante o **2° período do curso de Estatística e Ciência de Dados (UEPB)** para explorar os fundamentos de computação paralela, aceleração por hardware (CUDA) e visualização de dados em Python.

## Objetivo
Comparar o tempo de execução entre o processamento sequencial em **CPU** e o processamento paralelo em **GPU (NVIDIA T4)** na multiplicação de duas matrizes densas de dimensão **5000 x 5000** (25 milhões de elementos cada).

## Tecnologias Utilizadas
* **Python 3** (Google Colab)
* **NumPy:** Operações matriciais em CPU
* **PyTorch (CUDA):** Tensores e computação paralela em GPU NVIDIA
* **Matplotlib:** Visualização comparativa dos resultados

## Resultados Obtidos
* **CPU (NumPy):** ~1.92 segundos
* **GPU NVIDIA T4 (PyTorch):** ~0.088 segundos
* **Speedup:** A GPU foi **21.9 x mais rápida** que a CPU neste experimento.
