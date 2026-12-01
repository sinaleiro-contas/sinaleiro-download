# Segurança: conferir o arquivo de instalação

Baixe o Sinaleiro somente pela [página oficial](https://sinaleiro-contas.web.app/baixar) ou pelas [releases deste repositório](https://github.com/sinaleiro-contas/sinaleiro-download/releases).

Todas as versões são assinadas com o mesmo certificado. Para conferir, use o `apksigner` do Android SDK:

```bash
apksigner verify --print-certs sinaleiro.apk
```

O resultado precisa mostrar este SHA-256:

```
92:ED:4D:C8:91:C1:2B:1A:B6:F8:9E:0E:E7:DA:34:9B:09:84:FC:CA:7E:AA:11:5D:23:A6:0E:B0:A1:46:E3:BB
```

[Voltar ao README](README.md)
