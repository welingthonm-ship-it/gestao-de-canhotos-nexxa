# Gestão de Canhotos – Nexxa

Portal que confronta o relatório de NFs emitidas com o export do EasyDoc e mostra, por transportadora, as notas sem canhoto, com indicador de pendências e mensagem de cobrança pronta. Visual da Torre de Controle.

## Como funciona

- Cada NF do relatório é ligada ao EasyDoc pela chave **CNPJ do emissor + número + série**.
- **Com canhoto:** o relatório marca a digitalização como disponível, ou o EasyDoc tem a imagem aprovada.
- **Sem canhoto:** as demais (imagem reprovada aparece como “Reprovado”).
- **Prazo:** 2 dias úteis após a emissão (segunda a sexta, sem feriados nacionais; ajustável na tela).
- **Atraso:** dias úteis depois do prazo, até hoje, em faixas de 2 em 2 dias.
- **Viagem e motorista:** colunas VIAGEM e NOME MOTORISTA do relatório de NFs; quando vazias, vêm das rotas da Torre de Controle (`datasets/entregas_cliente`) pela rota e data da rota (emissão até +3 dias), buscadas sempre que o portal abre. A viagem da Torre é identificada pela data da rota e pela placa.
- **PDF para a transportadora:** lista das notas em aberto com aviso de retenção do pagamento na data de fechamento informada na tela.

## Consultas e baixa manual

- **Consulta de NF:** situação do canhoto de qualquer nota do relatório (sem canhoto, com canhoto pelo relatório/EasyDoc ou baixa manual).
- **Consulta de rota e baixa:** notas da rota com viagem e motorista; ao receber o canhoto físico, marca-se as notas, informa-se onde foi arquivado e dá-se a baixa. Cada baixa fica em `docs` → `canhotos/baixas/<data-hora>` com data e hora do canhoto físico, local de arquivo, observação, quem fez e quando. Estornos ficam registrados no mesmo documento.
- A lista das notas com canhoto (para a consulta) fica em `canhotos/ok`, gravada a cada envio de arquivos.

## Cruzar planilha com os canhotos

Na Consulta de NF, “Enviar planilha” aceita .xlsx ou .csv com o número da NF (ex.: “Numero Parcela” do relatório de títulos vencidos) e, se houver, a loja/cliente. A planilha é lida só no navegador (arquivos grandes, cheios de linhas vazias, são lidos em partes) e cada linha recebe a situação do canhoto. O relatório em Excel traz a aba Resumo (por situação e rede, com valores) e a aba Cruzamento (colunas originais + colunas do canhoto).

Bibliotecas servidas pelo site em `lib/`: jsPDF 2.5.1, jspdf-autotable 3.8.2 e SheetJS 0.18.5 (licenças na mesma pasta).

## Acesso

Login com o mesmo usuário e senha da Torre de Controle (Supabase do projeto `torre-de-controle-nexxa`). Só entra quem está na tabela `canhotos_acesso`; quem tem `editor = true` pode enviar novos arquivos. Estrutura em `supabase/canhotos.sql`.

## Dados

A base cruzada fica no banco (`docs` → `canhotos/base`). Planilhas e dados de notas, clientes e transportadoras **não** ficam neste repositório.

## Publicar na Vercel

Importar o repositório, Application Preset = **Other**, sem comando de build, Root Directory = `./`.
