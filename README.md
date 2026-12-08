# BackByte Agente — versões

Este repositório guarda só as versões publicadas do agente BackByte para Windows:

- o instalador (`BackByteAgente-Setup-<versão>.exe`);
- o binário do agente (`backbyte-agent-<versão>-windows-amd64.exe`);
- o manifesto de atualização (`manifest.json`), assinado com a chave Ed25519 do BackByte;
- os hashes SHA-256 de cada arquivo.

Os arquivos ficam na aba **Releases**. O agente instalado busca `releases/latest/download/manifest.json` e só aplica uma versão cuja assinatura confere com a chave fixa no próprio agente.

O código-fonte do BackByte não fica neste repositório.
