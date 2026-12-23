# TunewaveTV

Leitor IPTV (Xtream Codes) para Windows: TV em direto, filmes, séries e guia de programação.

> **Versão de testes.** Podem aparecer erros. Se encontrares algum, abre uma [Issue](../../issues).

## Download

### 👉 [Descarregar TunewaveTV para Windows (.zip, 35 MB)](https://github.com/xDanielTeixeira/TunewaveTV/releases/latest/download/TunewaveTV-windows-x64.zip)

Clica no link acima e o download começa logo.
**Não uses** o botão verde «Code → Download ZIP» nem o «Source code»: esses só trazem este texto, não a app.

[Notas de cada versão](../../releases)

## Instalar

1. Descarrega o `.zip` e extrai-o para uma pasta (por exemplo `Documentos\TunewaveTV`).
   Não corras a app de dentro do `.zip` sem a extrair.
2. Abre `tunewave_tv.exe`.
3. Se o Windows mostrar **«O Windows protegeu o seu PC»**, clica em **Mais informações → Executar mesmo assim**.
   O aviso aparece porque a app ainda não está assinada digitalmente.

Para atualizar, apaga a pasta antiga e extrai a nova versão. Os teus dados (login, favoritos, posições) ficam guardados.

## Atalhos de teclado

| Onde | Tecla | O que faz |
|---|---|---|
| Em qualquer ecrã | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` / `Ctrl+4` | TV em direto · Filmes · Séries · Guia |
| | `Ctrl+K` | Pesquisa global (canais, filmes e séries) |
| TV em direto | `F` ou `F11` | Ecrã inteiro |
| | `G` | Guia do canal |
| | `Ctrl+D` | Adicionar/remover dos favoritos |
| | `Page Up` / `Page Down` | Canal anterior / seguinte |
| Ecrã inteiro (TV) | `↑` / `↓` | Canal anterior / seguinte |
| | Números | Ir para o canal com esse número |
| Filmes e séries | `Espaço` | Pausa / continuar |
| | `←` / `→` | Recuar / avançar 10 segundos |
| | `↑` / `↓` | Avançar / recuar 1 minuto |
| | `Page Up` / `Page Down` | Episódio anterior / seguinte |
| Vídeo | `M` | Sem som |
| | `+` / `−` | Volume |
| | `Esc` | Sair do ecrã inteiro |

## Problemas comuns

**O antivírus bloqueou ou apagou um ficheiro.**
Acontece porque a app ainda não está assinada digitalmente. Restaura o ficheiro na quarentena do antivírus
e adiciona a pasta do TunewaveTV às exceções.

**Aparece um erro a dizer que falta uma DLL.**
A app foi aberta de dentro do `.zip`. Extrai a pasta toda (botão direito → *Extrair tudo*) e abre o
`tunewave_tv.exe` dessa pasta.

**Um canal não abre ou a imagem para.**
Na TV em direto, usa o botão **Testar sinal** (por cima da lista de canais) para ver a qualidade dos canais,
e o botão do velocímetro (**Testar a internet**) para medir a tua ligação. Assim percebes se o problema é da tua
rede ou do servidor IPTV.

## Desinstalar e onde ficam os dados

A app não tem instalador: para a desinstalar, basta apagar a pasta onde a extraíste.

Os teus dados (login, favoritos, posições dos filmes e o catálogo) ficam em:

```
%APPDATA%\com.tunewavetv\TunewaveTV
```

Cola este caminho na barra do Explorador de Ficheiros para abrir a pasta. Apaga-a se quiseres remover tudo ou
começar do zero.

## Histórico de versões

- **0.1.1** (23/12/2026): filmes e séries muito mais rápidos em catálogos grandes, atualização das listas mais leve, aviso quando a lista não atualiza, capas visíveis primeiro.
- **0.1.0** (23/12/2026): primeira versão de testes para Windows.

## Requisitos

- Windows 10 ou 11, 64 bits
- Uma subscrição IPTV com acesso Xtream Codes (servidor, utilizador e palavra-passe)

## Importante

O TunewaveTV é **apenas um leitor**: não inclui nem fornece canais, filmes ou outro conteúdo.
Usa-o só com serviços a que tenhas direito de acesso.
As credenciais ficam guardadas de forma segura no teu PC e só são enviadas para o teu servidor IPTV.
