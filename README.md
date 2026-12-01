<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Automação de minutas: contratos em PDF a partir de um formulário" />
</p>

<p align="center">
  <a href="https://github.com/matheuscassiano07/automacao-minuta-bevilacqua/actions/workflows/verificar.yml"><img src="https://github.com/matheuscassiano07/automacao-minuta-bevilacqua/actions/workflows/verificar.yml/badge.svg" alt="Verificar" /></a>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white&labelColor=000000" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white&labelColor=000000" alt="Flask" />
  <img src="https://img.shields.io/badge/LaTeX-000000?style=for-the-badge&logo=latex&logoColor=white&labelColor=000000" alt="LaTeX" />
  <img src="https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=white&labelColor=000000" alt="Docker" />
</p>

## Sobre
Ferramenta interna feita para o escritório Bevilacqua Arquitetura e Engenharia que gera o contrato de prestação de serviços de projeto arquitetônico em PDF. Em vez de editar o documento à mão a cada cliente, a pessoa preenche um formulário web e o sistema calcula os valores, escreve os números por extenso e compila um modelo LaTeX em PDF.

## O que ele faz
- Formulário web com nome, CPF, cidade, condomínio, metragem, valor do m² e data do contrato
- Calcula o valor total (metragem vezes valor do m²) e a parcela de 20%, formatando em reais no padrão brasileiro
- Escreve os valores por extenso em português com `num2words`
- Preenche as marcas `[[NOMECLIENTE]]`, `[[VALORTOTAL]]` e as demais do modelo `contrato_template.tex`, escapando caracteres especiais do LaTeX
- Compila o PDF e oferece a visualização da minuta no navegador ou o download como `Contrato_<cliente>.pdf`
- Gera um link de proposta para o cliente: guarda os dados em `proposta_store.json` e redireciona para um frontend de apresentação (endereço configurado em `FRONTEND_URL`)
- Remove os arquivos temporários depois de cada resposta

## Como funciona
```mermaid
flowchart LR
  A[Formulário Flask] --> B[Cálculo e valores por extenso]
  B --> C[Modelo contrato_template.tex]
  C --> D[Tectonic compila o LaTeX]
  D --> E[PDF: ver ou baixar]
  B --> F[Link de proposta para o frontend]
```

Rotas principais: `/` (formulário), `/minuta` (PDF no navegador), `/gerar` e `/gerar-pdf` (download), `/proposta` (redireciona para a apresentação), `/gerar-link-cliente` e `/proposta-dados/<slug>` (API JSON dos dados da proposta).

## Tecnologias
| Camada | Ferramentas |
| --- | --- |
| Backend | Python, Flask, Gunicorn |
| Documento | LaTeX (modelo `.tex`), Tectonic |
| Texto | num2words (valores por extenso em pt-BR) |
| Empacotamento | Docker (Python 3.10 slim com TeX Live) |

## Como rodar
Localmente (Windows):

```bash
git clone https://github.com/matheuscassiano07/automacao-minuta-bevilacqua.git
cd automacao-minuta-bevilacqua
pip install -r requirements.txt
python app.py
```

Abra `http://localhost:5000`. Na primeira geração, o app baixa sozinho o compilador Tectonic para a pasta `.tectonic`. Esse download está configurado para o executável do Windows.

Com Docker:

```bash
docker build -t minuta-bevilacqua .
docker run -p 10000:10000 minuta-bevilacqua
```

Observação: a imagem Docker instala o TeX Live, mas o código chama o Tectonic para Windows, então a geração de PDF no contêiner Linux depende de ajustar essa chamada.

## Estrutura
```
automacao-minuta-bevilacqua/
├── app.py                  # rotas Flask, cálculos e compilação do PDF
├── contrato_template.tex   # modelo do contrato com marcas [[...]]
├── templates/index.html    # formulário
├── image.png               # cabeçalho e rodapé do contrato
├── Dockerfile
└── requirements.txt
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
