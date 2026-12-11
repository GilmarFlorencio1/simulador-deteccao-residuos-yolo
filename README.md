# simulador-deteccao-residuos-yolo
Simulador interativo para calibração espacial (ROI/Ray-Casting) e rastreamento de resíduos flutuantes com YOLOv11 e ByteTrack.

# Simulador de Detecção e Calibração Espacial de Resíduos Flutuantes

Ferramenta computacional interativa desenvolvida como Produto Técnico-Tecnológico (PTT) para calibração espacial e operacional de sistemas de rastreamento de resíduos sólidos flutuantes por vídeo.

## Funcionalidades Principais
* **Detecção Híbrida e Rastreamento:** Integra detecção por aprendizado profundo (**YOLOv11**), subtração de fundo (**MOG2**) e rastreamento multiobjeto (**ByteTrack** / rastreamento personalizado).
* **Calibração Espacial Dinâmica:** Configuração interativa do polígono virtual da Região de Interesse (**ROI**) sobre a calha monitorada.
* **Validação Geométrica:** Implementação da lógica de *Ray-Casting* (incluindo bordas) para contagem efetiva dentro da área delimitada.
* **Modos de Operação:** Suporte a *Calibração Rápida* e *Simulação Completa* com ajuste de limiares de confiança e permanência mínima em quadros consecutivos.

## Instalação

1. Clone este repositório:

```bash
git clone https://github.com
cd NOME-DO-REPOSITORIO
```

2. Instale as dependências necessárias:

```bash
pip install -r requirements.txt
```

## Como Executar

1. Prepare os diretórios de entrada (`videos_entrada/` e `modelos/best.pt`) conforme indicado na seção de caminhos do código.
2. Execute o simulador (recomendado em ambiente **Google Colab** com GPU ativada):

```bash
python simulador_deteccao.py
```
```
*(Substitua os caminhos de entrada do vídeo e do modelo treinado `.pt` conforme as instruções internas do script).*
