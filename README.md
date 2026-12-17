# Gerador de QR Code

Aplicação web em Python para gerar códigos QR a partir de endereços informados, visualizar o resultado e baixar uma imagem PNG. Projeto de portfólio.

## Tecnologias
Python, Streamlit, qrcode e Pillow.

## Como executar

```bash
git clone https://github.com/EArtus/Gerador-QRcode.git
cd Gerador-QRcode
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Informe um endereço de teste, baixe o PNG e confira se o QR Code aponta para o endereço inserido. Não use links com credenciais ou tokens.


## Status
Projeto de estudo/portfólio, sem garantia de uso em produção. A execução ponta a ponta precisa ser validada no ambiente indicado. Use dados fictícios nos testes.
