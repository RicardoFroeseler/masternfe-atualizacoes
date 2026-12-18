
<div align="center">

<img src="imagens/icone.png" alt="Ícone do MasterNFe" width="110">

# MasterNFe

**Emissor de notas fiscais para Windows: rápido, prático e direto ao ponto.**

[![Versão](https://img.shields.io/github/v/release/RicardoFroeseler/masternfe-atualizacoes?label=vers%C3%A3o&color=2563EB)](https://github.com/RicardoFroeseler/masternfe-atualizacoes/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bits)-0F172A)](#requisitos)
[![NF-e](https://img.shields.io/badge/NF--e-modelo%2055-16A34A)](#o-que-ele-faz)
[![NFS-e](https://img.shields.io/badge/NFS--e-padr%C3%A3o%20nacional-16A34A)](#o-que-ele-faz)

### [⬇️ Baixar a versão mais recente](https://github.com/RicardoFroeseler/masternfe-atualizacoes/releases/latest)

</div>

---

![Tela de emissão da NF-e no MasterNFe](imagens/tela-nfe.png)

<p align="center"><sub>Tela com dados fictícios.</sub></p>

## O que ele faz

**Nota de produto (NF-e)**

- Venda, devolução de compra e exportação
- Carta de correção e cancelamento, com comprovante em PDF
- Conferência da nota **antes** de enviar à SEFAZ, com explicação do que corrigir
- DANFE em A4 ou cupom de 80 mm, com impressão automática opcional
- Campos da reforma tributária (IBS/CBS) e tributos aproximados (IBPT)

**Nota de serviço (NFS-e padrão nacional)**

- Janela própria, que pode ficar aberta junto com a da NF-e
- Para empresas do Simples Nacional (ME e EPP) e MEI
- Opcional: fica desligada até você ativar

**No dia a dia**

- Cadastro de clientes e mercadorias, com busca por CNPJ e CEP
- Entrada de notas de compra pelo XML e controle de estoque opcional
- Histórico, relatórios e envio mensal dos XMLs para a contabilidade
- Backup automático com o MasterBackup, que vem no mesmo instalador

<details>
<summary><b>Ver a tela da NFS-e</b></summary>

<br>

![Tela de emissão da NFS-e no MasterNFe](imagens/tela-nfse.png)

</details>

## Requisitos

- Windows 10 ou 11, 64 bits
- Internet
- Certificado digital **A1** da empresa, instalado no Windows
- Licença do MasterNFe (o arquivo `masterinfo.dat`), fornecida pela MaterPrint para cada CNPJ

## Como instalar

1. Abra a [versão mais recente](https://github.com/RicardoFroeseler/masternfe-atualizacoes/releases/latest) e baixe o arquivo **`MasterNFe-Setup-x.x.x.exe`**, na parte **Assets**.
2. Execute o instalador. O programa fica em `C:\MasterNFe`.
3. Copie o `masterinfo.dat` para dentro de `C:\MasterNFe`.
4. Abra o MasterNFe e preencha os dados da empresa na tela de configuração.

> [!NOTE]
> O Windows pode mostrar um aviso azul do SmartScreen. Se o arquivo foi baixado **desta página**, clique em **Mais informações** e depois em **Executar assim mesmo**.

> [!TIP]
> Os arquivos **Source code** são criados pelo próprio GitHub e não contêm o programa. Baixe sempre o `.exe`.

## Como atualizar

**Pelo programa:** quando sai uma versão nova, aparece o botão vermelho **Atualizar agora** no alto da tela. O MasterNFe baixa, confere e instala a atualização.

**Manualmente:** baixe o instalador novo e execute por cima do atual.

Nos dois casos, notas, cadastros, configurações e licença são mantidos.

## Segurança

Antes de instalar uma atualização, o programa confere a assinatura digital da MaterPrint e a integridade do arquivo. Se algo não bater, ele não instala.

Se baixar manualmente, você pode conferir o arquivo no PowerShell. O resultado deve ser igual ao código `sha256` que aparece ao lado do instalador, na página da versão:

```powershell
Get-FileHash .\MasterNFe-Setup-x.x.x.exe -Algorithm SHA256
```

## Suporte

Fale com a **MaterPrint** pelo mesmo contato em que você adquiriu a sua licença. Informe a versão, que aparece no alto da tela, e a mensagem de erro, se houver.

Não publique aqui no GitHub XMLs, certificados, senhas ou dados de clientes: esta página é pública.

## Sobre este repositório

Aqui ficam só os instaladores e as novidades de cada versão. O código-fonte não é público. O uso do MasterNFe depende de licença.

<div align="center">
<sub>MasterNFe é um produto da <b>MaterPrint</b>. Todos os direitos reservados.</sub>
</div>
