<p align="center">
  <img src="assets/logo-vassouras.png" alt="Universidade de Vassouras" width="400"/>
</p>

<h3 align="center">
  Universidade de Vassouras  
</h3>

---

### 📚 Curso: **Engenharia de Software**  
### 🖥️ Disciplina: **Inteligência Artificial e Machine Learning**  
### 👨‍🎓 Autor: **Matheus Beiruth**

---

# 🐦 Flappy Bird NEAT Agent

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.6.1-2D4D46?style=for-the-badge&logo=pygame&logoColor=white)
![NEAT](https://img.shields.io/badge/AI-NEAT-FF6F00?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> Uma aplicação prática de **Neuroevolução de Topologias Aumentadas (NEAT)** desenvolvida para criar um agente capaz de aprender a jogar Flappy Bird de forma autónoma, superando a performance humana.

![Demo do Projeto](assets/demo.gif)

## 🧠 Sobre o Projeto

Este projeto não é apenas uma recriação de um jogo clássico, mas um estudo de caso em **Aprendizagem por Reforço** e **Algoritmos Genéticos**. Diferente de scripts pré-programados, a IA aqui inicia o seu ciclo sem qualquer conhecimento prévio das regras do jogo.

Através de gerações sucessivas, o algoritmo:
1.  Gera uma população de redes neurais aleatórias.
2.  Testa cada indivíduo no ambiente do jogo.
3.  Seleciona os melhores desempenhos (baseado na distância percorrida).
4.  Aplica **crossover** e **mutação** para criar a próxima geração.

## ⚙️ Arquitetura da Rede Neural

O "cérebro" de cada pássaro é uma **Rede Neural FeedForward** que toma decisões em tempo real (30 vezes por segundo).

### Entradas (Inputs)
A rede recebe 3 dados sensoriais do ambiente:
1.  **Posição Y do Pássaro:** A altura atual do agente.
2.  **Distância Topo:** Distância vertical entre o pássaro e o cano superior.
3.  **Distância Base:** Distância vertical entre o pássaro e o cano inferior.

### Função de Ativação & Saída
* **Ativação:** A rede processa os inputs através de camadas ocultas (evoluídas dinamicamente).
* **Saída (Output):** Um único neurónio que utiliza uma função tangente hiperbólica (`tanh`). Se o valor for `> 0.5`, o pássaro salta.

### Função de Fitness (Recompensa)
Para guiar a evolução, o "fitness" (aptidão) é calculado da seguinte forma:
* **+0.1 ponto** por cada frame que o pássaro sobrevive (incentiva a sobrevivência).
* **+10 pontos** por cada cano ultrapassado (incentiva o progresso).
* **-1 ponto** ao colidir (penaliza o erro).

## 🚀 Instalação e Execução

### Pré-requisitos
* Python 3.10 ou superior

### Passo a Passo

### 1. **Clone o repositório**
   ```bash
   git clone [https://github.com/BeiruthDEV/flappy-bird-neat-agent.git](https://github.com/BeiruthDEV/flappy-bird-neat-agent.git)
   cd flappy-bird-neat-agent
   ```

### 2. Instale as dependências
```bash
pip install -r requirements.txt
# Ou manualmente: pip install pygame neat-python
```

3. Execute o projeto
```bash
python src/main.py
```
Modo,Descrição
Jogar (Humano),Teste as suas habilidades manualmente (Barra de Espaço para pular).
Treinar IA,Inicia o processo evolutivo do zero. Você verá a população evoluir em tempo real. O melhor genoma será salvo automaticamente em models/best.pkl.
Assistir IA,Carrega o modelo treinado (best.pkl) e demonstra o desempenho máximo alcançado pela rede neural.

## 🛠️ Tecnologias Utilizadas
Linguagem: Python

Motor Gráfico: Pygame (Renderização e física)

Inteligência Artificial: neat-python (Implementação do algoritmo genético)

## 📈 Resultados Observados
Normalmente, a IA atinge um estado "invencível" por volta da geração 10 a 20, dependendo da configuração de mutação definida em config.txt.

## Autor
Matheus Beiruth Desenvolvido como parte da disciplina de Inteligência Artificial e Machine Learning (Engenharia de Software - Universidade de Vassouras).

