# Desafio de login · Robot Framework

Projeto introdutório de automação web que verifica autenticação no [Practice Test Automation](https://practicetestautomation.com/practice-test-login/). Os três cenários cobrem um acesso válido e as mensagens exibidas quando o usuário ou a senha estão incorretos.

## Cenários

| Cenário | Verificação |
| --- | --- |
| Login válido | Preenche as credenciais de demonstração e aguarda a mensagem “Logged In Successfully”. |
| Usuário inválido | Confirma a mensagem “Your username is invalid!”. |
| Senha inválida | Confirma a mensagem “Your password is invalid!”. |

Os casos compartilham a abertura e o fechamento do navegador. Os seletores, os dados de demonstração e as palavras-chave de interação ficam em arquivos separados.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| `tests/login_tests.robot` | Casos de login e validações. |
| `pages/login_page.robot` | Palavras-chave de navegação, preenchimento dos campos e verificação das mensagens. |
| `resources/variables.robot` | URL, navegador, seletores e dados de demonstração. |

## Pré-requisitos

- Python 3.10 ou superior
- Google Chrome instalado
- Conexão com a internet para acessar o site de demonstração e obter o driver compatível pelo Selenium Manager

## Instalação e execução

No PowerShell, na raiz do repositório:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install robotframework robotframework-seleniumlibrary
robot -d results tests/login_tests.robot
```

O Robot Framework grava `report.html`, `log.html` e `output.xml` no diretório `results/`. Abra `results/report.html` no navegador para consultar o resumo.

## Tecnologias

Robot Framework, SeleniumLibrary, Selenium WebDriver e Google Chrome.

Os dados de login no arquivo de variáveis são as credenciais públicas fornecidas pelo próprio site para exercícios. O projeto é destinado à prática em ambiente de demonstração.
