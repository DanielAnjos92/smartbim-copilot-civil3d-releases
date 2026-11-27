# SmartBIM Copilot Civil 3D: atualizações

Este repositório guarda as versões publicadas do **SmartBIM Copilot Civil 3D**. O add-in instalado as lê sozinho toda vez que o Civil 3D abre. O código-fonte fica fora daqui.

Não edite à mão: o conteúdo é gerado pelo `tools\release.ps1` do projeto.

```
releases/
  versao.txt            versão publicada (o gatilho da atualização; sobe por último)
  notas.txt             texto curto mostrado na janela de atualização
  addin/2025|2026|2027  add-in por versão do Civil 3D
  addin/roslyn          motor C#
  addin/comum           PackageContents.xml e o atualizador
  ponte/                ponte MCP do Claude
  conhecimento/         base de conhecimento
```

Cada pasta tem um `manifest.json` com o SHA-256 de cada arquivo. O add-in baixa só o que mudou e confere o SHA-256 antes de aplicar.
