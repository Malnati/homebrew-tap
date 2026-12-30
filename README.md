# homebrew-tap

Instale o [Private CLI](https://github.com/Malnati/private-cli) no macOS com o [Homebrew](https://brew.sh/pt-br/). A fórmula inclui Python e suporte a QR Codes e funciona em Macs Apple Silicon e Intel.

```bash
brew install malnati/tap/private-cli
private --version
private-send --help
private provider list
```

Para atualizar, use `brew update` e `brew upgrade private-cli`. Para remover, execute `brew uninstall private-cli`. O Homebrew preserva os perfis e as integrações do usuário.

## Manutenção

A [sincronização](https://github.com/Malnati/homebrew-tap/actions/workflows/sync.yml) verifica a última [release estável do Private CLI](https://github.com/Malnati/private-cli/releases/latest) a cada seis horas. Para antecipá-la, abra **Actions → Sincronizar Private CLI → Run workflow** na branch `main`.

Quando a sincronização publica uma nova versão, o [workflow de instalação](https://github.com/Malnati/homebrew-tap/actions/workflows/test.yml) valida o tap público em Macs Apple Silicon e Intel. Se a versão já estiver atualizada, a sincronização termina sem iniciar os testes no macOS. Em pull requests, os testes usam a fórmula proposta.

A fórmula é publicada e testada no [repositório de origem](https://github.com/Malnati/private-cli/blob/main/docs/release.md). Faça alterações no modelo de origem para preservá-las na próxima versão. A sincronização usa o token do próprio tap e dispensa credenciais compartilhadas entre repositórios.
