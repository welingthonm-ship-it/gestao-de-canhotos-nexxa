# Gestão de Canhotos – Nexxa

Portal que confronta o relatório de NFs emitidas com o export do EasyDoc e mostra, por transportadora, as notas sem canhoto, com indicador de pendências e mensagem de cobrança pronta. Visual da Torre de Controle.

## Como funciona

- Cada NF do relatório é ligada ao EasyDoc pela chave **CNPJ do emissor + número + série**.
- **Com canhoto:** o relatório marca a digitalização como disponível, ou o EasyDoc tem a imagem aprovada.
- **Sem canhoto:** as demais (imagem reprovada aparece como “Reprovado”).
- **Vencida:** sem canhoto há mais dias que o prazo escolhido na tela.

## Acesso

Login com o mesmo usuário e senha da Torre de Controle (Supabase do projeto `torre-de-controle-nexxa`). Só entra quem está na tabela `canhotos_acesso`; quem tem `editor = true` pode enviar novos arquivos. Estrutura em `supabase/canhotos.sql`.

## Dados

A base cruzada fica no banco (`docs` → `canhotos/base`). Planilhas e dados de notas, clientes e transportadoras **não** ficam neste repositório.

## Publicar na Vercel

Importar o repositório, Application Preset = **Other**, sem comando de build, Root Directory = `./`.
