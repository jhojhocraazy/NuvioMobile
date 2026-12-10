# AGENTS.md — Diretriz local de localização: NuvioMobile

## 1. Domínio e Escopo Lexical Absoluto
- Central multimídia multi-plataforma em Compose Multiplatform (Android e iOS) que agrega catálogo, player próprio e serviços de rastreio/curadoria: Nuvio TV, Trakt TV, MDBList e Bingers, conectados por uma camada de sincronização.
- O usuário é cinéfilo que mantém histórico e listas de títulos em rastreador. A expectativa de vocabulário vem dessas telas, não de um manual de tradução genérico.
- O foco de escrita de localização pt-BR é exclusivo e restrito. É terminantemente proibido alterar ou criar qualquer arquivo fora do diretório completo: `composeApp/src/commonMain/composeResources/values-pt-rBR/`. A governança e as travas deste documento aplicam-se integralmente a toda a árvore de módulos deste caminho (strings.xml, strings_mdblist.xml, strings_party.xml, strings_pip.xml, strings_ratings.xml, strings_servers.xml e demais equivalentes).

## 2. Trava de Paridade Inegociável e Regra do Marco Zero (No Fetch, No Game)
- Fica terminantemente PROIBIDA a criação, injeção ou inferência de qualquer chave de tradução nova em qualquer arquivo do diretório completo `composeApp/src/commonMain/composeResources/values-pt-rBR/` que não possua um par idêntico, caractere por caractere, cadastrado no respectivo arquivo correspondente em inglês original do desenvolvedor na rota completa de origem: `composeApp/src/commonMain/composeResources/values/`.
- REGRA DO MARCO ZERO (APLICAÇÃO LOCAL E HUB): É proibido emitir relatórios de paridade, diferença de chaves, processar automações ou propor atualizações sem antes garantir que o ambiente de execução (seja o HD local ou o Hub autônomo no GitHub Actions) esteja 100% sincronizado com as referências vivas do desenvolvedor (`upstream`).
- Tanto localmente quanto na nuvem, o sistema deve executar obrigatoriamente a busca de histórico no upstream antes de avaliar os catálogos. No ambiente Windows local, a busca deve utilizar mandatoriamente o mecanismo alternativo de segurança de rede (`git -c http.sslBackend=openssl fetch --all --prune --no-tags`) para contornar falhas de certificado schannel e garantir a comunicação. Chaves pendentes só são válidas se cruzadas contra o upstream vivo através do mapeamento com a rota de origem completa `composeApp/src/commonMain/composeResources/values/`.

## 3. Protocolo de Inferência Semântica
1. Nunca traduzir chave isolada. Uma chave de status é uma posição num eixo, não uma palavra.
2. Reconstruir o eixo pela família. Liste todas as chaves irmãs e leia o arquivo correspondente na rota de origem completa `composeApp/src/commonMain/composeResources/values/` inteiro. O contraste entre os membros revela se o eixo é janela de lançamento, estado temporal, disponibilidade ou etapa de fluxo. Só depois escolha o termo.
3. Confirmar no consumidor. `grep` pela chave em `composeApp/src` para ver o componente, o espaço e a área disponível. Um emblema/etiqueta de 14 caracteres não aceita a tradução "correta" de 25.
4. Buscar evidência de mercado. Como os apps de streaming e os rastreadores usados pelo público brasileiro rotulam esse mesmo estado? Cite a fonte consultada; intuição não conta como evidência.
5. Testar fluidez. Leia como se estivesse navegando rápido. Se a palavra parece tradução de palavra, refaça.
6. Registrar termo, evidência e alternativa rejeitada no Registro de Decisões.

## 4. Invariantes Técnicas e de Idioma
- `%1$s`, `%1$d`, `&amp;`, `\'` e nomes de campo de API (`tmdb_id`, `imdb_id`) intactos em todos os módulos do caminho `composeApp/src/commonMain/composeResources/values-pt-rBR/`.
- Toda e qualquer saída de log técnico local, relatório físico ou mensagem de commit temporária gerada pelo sistema deve adotar única e exclusivamente o idioma português brasileiro em padrão técnico formal, sendo proibida a mistura de jargões estrangeiros ou termos híbridos.
- Nomes de serviço não se traduzem nem se flexionam (Nuvio TV, Trakt TV, MDBList, Bingers).
- Nenhuma string de UI criada em formato fixado no código dentro de arquivos Kotlin (.kt).

## 5. Critérios de Aceitação
- Emblema/etiqueta ≤ 14 caracteres; rótulo de seção ≤ 32; descrição ≤ 100 nas strings da rota `composeApp/src/commonMain/composeResources/values-pt-rBR/`.
- Caixa de frase, sem ponto final em título de seção.
- Ação no infinitivo; estado no particípio/adjetivo, nunca em gerúndio.
- Consistência: o mesmo estado tem a mesma palavra em toda a árvore de recursos e arquivos do diretório.
- Zero decalque de estrutura inglesa.

## 6. Proibições
- Tradução literal crua de chave de status (produz termo tecnicamente defensável e visualmente errado).
- Escolher termo por dicionário sem reconstruir o eixo da família de chaves na rota de origem.
- Realizar qualquer modificação ou leitura de arquivos fora do diretório de recursos restrito e completo definido na Seção 1.

## 7. Verificação e Governança Upstream
- Toda alteração ou verificação em qualquer arquivo do diretório deve ser submetida ao validador sintático XML local ("pwsh -c '[xml](Get-Content...)'") antes de qualquer relatório para garantir que nenhuma tag ou escape quebre a compilação do Gradle do desenvolvedor.
- Se houver necessidade de gerar corpos textuais explicativos de solicitações de mescla, o modelo é obrigado a ler e preencher integralmente todas as seções do `.github/PULL_REQUEST_TEMPLATE.md` do repositório, respeitando o `CONTRIBUTING.md` para evitar rejeições automatizadas em CI.

## 8. Registro de Decisões

| chave | arquivo | EN | família/eixo inferido | pt-BR escolhido | evidência | alternativa rejeitada | motivo |
| --- | --- | --- | --- | --- | --- | --- | --- |

## 9. Entrega por Arquivo e Gatilho de Fila Zerada

- Toda entrega de tradução é dividida em **1 Pull Request por arquivo `.xml` individual** do diretório `composeApp/src/commonMain/composeResources/values-pt-rBR/`. É proibida PR que misture dois ou mais arquivos de catálogo.
- Toda PR de tradução é marcada com a etiqueta **`i18n-batch`**. PR sem a etiqueta não entra na fila consolidada.
- A PR contém exclusivamente o arquivo do seu lote, mais nada: sem `AGENTS.md`, sem `baseline.json`, sem `.github/`.
- O envio ao repositório oficial é consolidado, não por arquivo: quando a última PR de tradução é mesclada, a fila zera e o workflow central `nuvio-upstream.yml`, no repositório `jhojhocraazy/opensource-ptbr-manager`, abre uma única PR em `NuvioMedia/NuvioMobile` com o diretório `values-pt-rBR/` inteiro, a partir de `upstream/cmp-rewrite`. Nenhum workflow de contribuição reside neste fork.
- Enquanto houver qualquer PR aberta com `i18n-batch`, o envio consolidado permanece bloqueado; a esteira central apenas registra a fila pendente.
- **Idioma por destino:** toda PR submetida ao repositório oficial (`NuvioMedia/NuvioMobile`) é redigida integralmente em inglês, idioma nativo do projeto, incluindo título, corpo e as 11 seções do template. O português brasileiro fica reservado às PRs de revisão interna no fork.

## 10. Validacao de Workflows e Centralizacao

- Toda edicao em `.github/workflows/*.yml` exige validacao estatica obrigatoria: cada bloco `run:` com `shell: pwsh` deve passar por `[System.Management.Automation.Language.Parser]::ParseInput`, alem do validador YAML, antes de qualquer commit.
- E proibido usar here-string de aspas duplas (`@"` ... `"@`) para corpos Markdown em PowerShell: o acento grave e escape e gera `ParserError: The Unicode escape sequence is not valid`.
- Nenhum workflow e considerado pronto sem teste real via `workflow_dispatch` na nuvem.
- A orquestracao agendada dos projetos fica centralizada no repositorio `opensource-ptbr-manager`; o NuvioMobile e o modelo de referencia. Os workflows de sincronizacao e contribuicao nao residem mais no fork.
