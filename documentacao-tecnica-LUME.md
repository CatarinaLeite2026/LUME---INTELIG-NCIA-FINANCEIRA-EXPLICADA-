# LUME — Documentação técnica

**Versão 5.3 · Inteligência financeira explicada**

Arquitetura, regras de negócio, metodologia de cálculo, funcionalidades, testes e instruções de avaliação da demonstração web.

Revisão: 04/12/2026 · MVP para hackathon · Dados fictícios.

## Sumário

- [01 · Visão geral e escopo](#produto)
- [02 · Acesso e roteiro de avaliação](#acesso)
- [03 · Perfis, funcionalidades e permissões](#perfis)
- [04 · Arquitetura e fluxo de processamento](#arquitetura)
- [05 · Dados fictícios e dicionário de dados](#dados)
- [06 · Motor financeiro e rastreabilidade](#calculo)
- [07 · Contratos da API demonstrativa](#api)
- [08 · Importação, qualidade e auditoria](#importacao)
- [09 · Relatórios e exportação](#relatorios)
- [10 · Análises estatísticas, cenários e metas](#simulacoes)
- [11 · Assistente Lina e educação financeira](#lina)
- [12 · Interface, responsividade e acessibilidade](#interface)
- [13 · Testes e evidências](#testes)
- [14 · Tecnologias, terceiros e licenças](#licencas)
- [15 · Segurança, privacidade e limitações](#seguranca)
- [16 · Evolução e entrega](#roadmap)

<a name="produto"></a>

## 01 · Visão geral e escopo

A LUME transforma extratos de investimentos internacionais em informações compreensíveis, distinguindo a valorização dos ativos, o efeito do câmbio, o dinheiro depositado ou retirado e os custos registrados. O objetivo é que um investidor iniciante consiga entender as principais razões da mudança do patrimônio sem depender de conhecimento técnico.

O produto combina inteligência financeira explicável, educação e planejamento. A Lina é a mascote e assistente por texto, responsável por contextualizar os resultados. A aplicação não realiza operações financeiras nem fornece recomendações individualizadas de compra ou venda.

> **Escopo desta documentação:** versão 5.3, demonstração web estática para hackathon. A primeira versão em Python/SQLite é um antecedente do projeto, não uma dependência da demo atual. Não há servidor de aplicação, banco remoto ou IA generativa em execução nesta versão.

- 3 perfis
- 37 telas por perfil, somadas
- 60 extratos mensais
- 5 carteiras fictícias

---

<a name="acesso"></a>

## 02 · Acesso e roteiro de avaliação

O endereço público da demonstração é o GitHub Pages do repositório LUME. O avaliador deve receber esse endereço, não um arquivo ZIP. Não é necessário instalar programas, extensões, cadastrar conta, informar dados pessoais ou fornecer um extrato próprio.

1. Abra a URL da demonstração em um navegador moderno, preferencialmente em uma janela anônima.
2. Selecione Investidor, Assessor financeiro ou Administrador na tela de entrada.
3. Explore o menu agrupado e as abas internas. Para mudar de perfil, use a opção de saída/troca de perfil.
4. Para repetir o teste com a base original, use a opção de restaurar dados na entrada ou na área administrativa.

| Perfil | Roteiro sugerido | Resultado esperado |
| --- | --- | --- |
| Investidor | Visão geral → selecionar mês → Minha carteira → Jornada do dinheiro → Documentos → Relatórios. | Identificar saldo, ganho após taxas e a origem da diferença. Baixar PDF ou Word. |
| Investidor | Documentos → Importar extrato → Experimentar extrato de exemplo. | Análise de três meses, sem necessidade de arquivo. Exportar o relatório da prévia. |
| Investidor | Planejamento → Simulador e Metas; Lina ensina → Biblioteca e Trilhas. | Alterar hipóteses, cadastrar meta e responder quiz. |
| Assessor | Meus clientes → selecionar cliente → Análise financeira → Documentos. | Consultar exclusivamente as carteiras autorizadas na interface e gerar relatório. |
| Administrador | Dados e auditoria → Extratos, Qualidade, Logs; Usuários e permissões. | Inspecionar registros, alterar um extrato fictício e observar inconsistências ou logs. |

### Publicação e endereço da documentação

Publique o index.html da versão 5.3 na raiz do repositório público, configure Settings → Pages → Deploy from a branch → main → / (root). Envie este arquivo de documentação à mesma raiz com o nome `documentacao-tecnica-LUME.html`. A documentação poderá então ser acessada no endereço do projeto acrescido desse nome. O endereço efetivo depende do usuário e do repositório; não foi fornecido nem verificado nesta revisão.

```
https://SEU-USUARIO.github.io/LUME/
https://SEU-USUARIO.github.io/LUME/documentacao-tecnica-LUME.html
```

---

<a name="perfis"></a>

## 03 · Perfis, funcionalidades e permissões

| Área | Investidor | Assessor | Administrador |
| --- | --- | --- | --- |
| Visão geral | Carteira individual | Resumo dos clientes | Indicadores da plataforma |
| Dados financeiros | Consulta própria | Consulta de clientes vinculados | Gerenciamento de extratos |
| Planejamento | Simulador e metas | Simulador individual | — |
| Documentos | PDF, DOCX, CSV e importação | Relatórios individuais e CSV consolidado | Consulta administrativa |
| Educação | Biblioteca, trilhas, quizzes | Biblioteca, trilhas, quizzes | Biblioteca, trilhas, quizzes e governança |
| Lina | Atendimento próprio | Atendimento contextual do cliente | — |
| Gestão | — | Radar, agenda e anotações | Usuários, vínculos, configurações, qualidade e logs |

### Organização dos menus

Investidor: Visão geral; Minha carteira (Resultados, Jornada, Entradas e saídas, Taxas, Histórico, Diagnóstico); Planejamento (Simulador, Metas); Documentos (Relatórios, Importar extrato); Lina ensina (Biblioteca, Trilhas e desafios); Lina · Assistente.

Assessor: Visão geral; Meus clientes (Clientes, Radar e agenda); Análise financeira (Resultados, Jornada, Entradas e saídas, Taxas, Histórico, Diagnóstico, Simulador); Documentos; Lina ensina; Lina · Assistente.

Administrador: Visão geral; Usuários e permissões; Dados e auditoria (Conjuntos de dados, Extratos, Qualidade, Logs e erros); Lina ensina; Configurações.

O assessor pode registrar anotações e contatos fictícios, consultar meses negativos e apresentar informações em modo de apresentação. O radar é ordenado pela quantidade de meses negativos, não por uma previsão de risco. As restrições de acesso são funcionais dentro da demonstração, não uma barreira de segurança contra manipulação do navegador.

---

<a name="arquitetura"></a>

## 04 · Arquitetura e fluxo de processamento

A demonstração é uma aplicação de página única, executada integralmente no navegador. HTML, CSS, JavaScript, dados iniciais e imagens da Lina estão incorporados em um arquivo index.html. O servidor estático entrega o arquivo; os cálculos e interações não dependem de chamadas remotas de API.

```
GitHub Pages — Hospedagem estática
↓
index.html · Navegador — Interface, estado, eventos
↓
Demo.request() · API simulada — Permissões e operações locais
↓
DEMO_SEED → base em memória → Demo.calculate() — Dados fictícios e processamento financeiro
↓
Dashboards · Lina · gráficos · relatórios
```

### Mapa dos componentes do código

| Componente | Responsabilidade |
| --- | --- |
| DEMO_SEED | Estrutura inicial de usuários, extratos, vínculos, logs e configurações. |
| Demo | Cópia da base, sessão fictícia, validação, controle de perfil, CRUD e cálculo. |
| S | Estado da interface: usuário, cliente, período, página, dados e mensagens. |
| V5 | Metas, anotações, favoritos, quizzes, importação, simulador, acessibilidade e visitas. |
| navGroups / groupedNav / groupedTabs | Navegação agrupada por perfil. |
| render / navigate / enter | Renderização, transições entre páginas e entrada no perfil. |
| reportData / reportSections / chartsFor | Seleção de dados, narrativa do relatório e especificações de gráficos. |
| makePDF / makeDOCX / zipStore | Geração de arquivos e empacotamento DOCX. |
| answerLocal / pickMonth / chatTopic | Interpretação de perguntas, contexto e respostas. |
| parseImport / qualityPage | Importação, validação e auditoria de continuidade. |

### Estado e ciclo de vida

As alterações permanecem em memória enquanto a página está em execução. Recarregar a página reinicializa a base. Trocar o perfil não equivale necessariamente a restaurar a base: use a restauração explícita se precisar repetir um cenário. A ausência de servidor torna as sessões independentes entre diferentes abas e avaliadores, mas impede persistência permanente.

---

<a name="dados"></a>

## 05 · Dados fictícios e dicionário de dados

A base inicial contém sete usuários, 60 extratos (12 por investidor), cinco vínculos e registros demonstrativos de configuração/log. O período é dezembro de 2025 a novembro de 2026. Não existe conexão a contas bancárias, corretoras ou cotações reais.

| ID | Nome fictício | Perfil |
| --- | --- | --- |
| 1 | Mariana Costa | Investidor |
| 2 | Rafael Mendes | Investidor |
| 3 | Camila Ribeiro | Investidor |
| 4 | Lucas Almeida | Investidor |
| 5 | Beatriz Santos | Investidor |
| 6 | André Martins | Assessor |
| 7 | Admin LUME | Administrador |

| Entidade / campo | Tipo lógico | Descrição |
| --- | --- | --- |
| users.id / name / email | Número / texto | Identificação fictícia. |
| users.role / active | Enum / indicador | investor, advisor, admin; conta ativa ou inativa. |
| assignments.advisor_id / investor_id | Número | Vínculo demonstrativo de autorização. |
| statements.id / user_id | Número | Identificador do extrato e investidor. |
| month | AAAA-MM | Mês de referência. |
| opening_usd / closing_usd | Decimal USD | Saldos inicial e final. |
| fx_start / fx_end | Decimal BRL/USD | Cotações inicial e final, positivas. |
| deposits_usd / withdrawals_usd / fees_usd | Decimal USD | Movimentações e custos, não negativos. |
| source / updated | Texto / data | Origem declarada e atualização. |
| logs / settings | Registros locais | Operações e preferências demonstrativas. |

Os nomes e e-mails são ilustrativos; coincidências com pessoas reais não são intencionais. Não devem ser inseridas informações pessoais, bancárias ou reais durante a avaliação.

---

<a name="calculo"></a>

## 06 · Motor financeiro e rastreabilidade

O cálculo é implementado em `Demo.calculate(r)`. A decomposição separa o resultado dos ativos em USD, a conversão cambial e os fluxos externos. Os valores em reais são arredondados a centavos; o componente cambial residual garante que a soma dos componentes corresponda à mudança patrimonial.

| Variável | Significado |
| --- | --- |
| SI, SF | Saldos inicial e final em USD |
| CI, CF | Cotação inicial e final em BRL/USD |
| A, R, T | Aportes, resgates e taxas em USD |

```
Saldo inicial BRL = SI × CI
Saldo final BRL   = SF × CF
Ativos USD        = SF − SI − A + R + T
Ativos BRL        = Ativos USD × CI
Aportes BRL       = A × CF
Resgates BRL      = R × CF
Taxas BRL         = T × CF
Câmbio BRL        = Saldo final − Saldo inicial − Ativos BRL
                   − Aportes BRL + Resgates BRL + Taxas BRL
Resultado líquido = Ativos BRL + Câmbio BRL − Taxas BRL
Variação          = Resultado líquido + Aportes BRL − Resgates BRL
Resultado %       = Resultado líquido / Saldo inicial × 100
```

O percentual é nulo quando o saldo inicial é zero. A cotação de fechamento é utilizada para os fluxos por falta de datas e cotações individuais. O câmbio residual inclui a interação entre ativo e moeda, além de eventuais arredondamentos. Não se trata de cálculo de rentabilidade TWR ou MWR.

### Exemplo reproduzível · Mariana Costa, novembro de 2026

| Entrada original | Valor |
| --- | --- |
| Saldo inicial | US$ 25.965,12 |
| Saldo final | US$ 27.459,71 |
| Câmbio inicial / final | R$ 5,38 / R$ 5,42 por USD |
| Aporte / resgate / taxa | US$ 750,00 / US$ 0,00 / US$ 8,40 |

| Componente calculado | Valor BRL |
| --- | --- |
| Saldo inicial | R$ 139.692,35 |
| Efeito dos ativos | + R$ 4.051,09 |
| Efeito cambial | + R$ 1.068,72 |
| Depósitos | + R$ 4.065,00 |
| Retiradas | R$ 0,00 |
| Taxas | − R$ 45,53 |
| Resultado líquido | R$ 5.074,28 |
| Saldo final | R$ 148.831,63 |

> O saldo aumentou R$ 9.139,28, mas somente R$ 5.074,28 correspondem ao ganho após taxas. O restante é o dinheiro novo depositado. O ganho pode ser uma valorização não realizada.

Verificação executada nesta revisão: todos os 60 extratos satisfazem a igualdade entre saldo final e saldo inicial mais os componentes, com diferença de zero centavos após arredondamento.

---

<a name="api"></a>

## 07 · Contratos da API demonstrativa

As rotas abaixo representam chamadas à função local `Demo.request(path, method, payload)`, não endpoints HTTP publicados. Elas não devem ser tratadas como uma API de produção. Os métodos apresentados representam os usos esperados pela interface.

| Rota | Método / dados | Acesso e finalidade |
| --- | --- | --- |
| /config | GET | Configuração da demo; cadastro desativado. |
| /demo-login | POST role | Entrada direta por perfil. |
| /login | POST email, password, role | Compatibilidade interna com credenciais fictícias; não é exigida na entrada. |
| /reset-demo | POST | Restauração da base demonstrativa. |
| /me · /logout | GET / operação de saída | Identidade ou encerramento da sessão. |
| /portfolio?client=ID | GET | Carteira autorizada e extratos calculados. |
| /clients | GET | Lista de clientes permitidos. |
| /report-event | POST client, month, format | Registro da geração de relatório. |
| /assistant | POST client, month, question | Consulta de extrato e validação de pergunta. |
| /admin/overview | GET | Indicadores administrativos. |
| /admin/users | GET | Lista de usuários. |
| /admin/users/ID | PUT role, active | Alterar perfil/estado. |
| /admin/assignments | GET / alteração de vínculo | Consultar ou habilitar vínculo. |
| /admin/statements | GET / POST | Listar ou inserir extrato. |
| /admin/statements/ID | PUT / DELETE | Editar ou remover extrato. |
| /admin/logs | GET | Consultar até 300 registros mais recentes. |
| /admin/settings | GET / alteração | Preferências demonstrativas. |

O controle verifica o usuário ativo, o papel de administrador nas rotas administrativas e o vínculo assessor–investidor nas consultas. O módulo impede a remoção do próprio acesso administrativo pela interface e rejeita extratos duplicados do mesmo investidor/mês. As verificações podem ser contornadas por quem manipula o código cliente; não são controles de produção.

---

<a name="importacao"></a>

## 08 · Importação, qualidade e auditoria

O importador aceita CSV com delimitador ponto e vírgula ou vírgula, colunas obrigatórias, de 1 a 120 registros e limite de 500.000 caracteres de texto (aproximadamente 500 KB em ASCII). Suporta vírgula decimal quando o delimitador é ponto e vírgula. Não é um parser CSV completo: campos com delimitadores incorporados não são aceitos.

```
month;opening_usd;closing_usd;fx_start;fx_end;deposits_usd;withdrawals_usd;fees_usd
2026-11;25965.12;27459.71;5.38;5.42;750;0;8.4
```

O parser rejeita campos ausentes, colunas incompatíveis, meses inválidos ou duplicados, valores não numéricos, negativos, acima de 10¹² e cotações não positivas. Os registros são ordenados cronologicamente. A prévia importada é isolada da carteira cadastrada e permite gerar PDF e Word.

Na prévia, a continuidade é verificada por meses consecutivos e diferença de saldo em reais acima de R$ 0,02. Na área administrativa, a verificação compara fechamento e abertura em USD (tolerância US$ 0,01) e cotação (tolerância 0,000001), além da sequência de meses. O exemplo integrado reutiliza até os três últimos extratos da carteira atual.

Logs e indicadores de visitas são demonstrativos e mantidos apenas em memória. Não constituem trilha de auditoria imutável.

---

<a name="relatorios"></a>

## 09 · Relatórios e exportação

O usuário pode gerar relatórios mensais ou históricos, inclusive a partir da conversa com Lina. O relatório mensal usa o histórico disponível até o mês selecionado; o histórico completo consolida os registros disponíveis. Os textos contextualizam o impacto de cada componente, com resumo inicial, explicação em linguagem simples, comparação entre meses, hipóteses futuras e apêndice de metodologia.

| Formato | Implementação | Conteúdo |
| --- | --- | --- |
| PDF | Gerador nativo JavaScript; paginação e primitivas gráficas. | Texto e quatro gráficos incorporados. |
| DOCX | Office Open XML, imagens de gráficos via Canvas, ZIP sem compressão e CRC32. | Texto editável e gráficos incorporados. |
| CSV | Texto delimitado por ponto e vírgula, BOM UTF-8, formatação decimal e escape de campos. | Dados originais e campos calculados. |

Os quatro gráficos são: evolução do saldo, ganhos e perdas após taxas, composição da mudança patrimonial e cenários futuros. Os gráficos no site permitem interação com mouse, teclado em elementos habilitados e toque; os gráficos nos documentos exportados são estáticos.

O compartilhamento por e-mail prepara um rascunho com assunto e resumo. O cliente de e-mail é responsável pelo envio e o usuário anexa o arquivo manualmente. Em navegadores compatíveis, a Web Share API permite compartilhar o PDF por aplicativos instalados. Não há serviço de e-mail ou envio automático.

---

<a name="simulacoes"></a>

## 10 · Análises estatísticas, cenários e metas

### Comparação entre meses

São avaliadas diferenças entre os resultados líquidos, aportes, resgates, taxas e efeitos cambiais. A comparação respeita o período disponível; lacunas são sinalizadas. Exemplo de outubro para novembro de 2026: o resultado líquido da Mariana passou de −R$ 658,48 para +R$ 5.074,28, uma diferença de R$ 5.732,76.

### Correlação de Pearson

Quando há pelo menos três observações e variância não nula, calcula-se a correlação linear entre efeito cambial e resultado líquido. O indicador varia entre −1 e +1. Como o resultado líquido contém o próprio efeito cambial, existe relação matemática estrutural; não se deve interpretar o coeficiente como prova de causalidade.

```
r = Σ[(xi − média(x))(yi − média(y))] /
    √[Σ(xi − média(x))² × Σ(yi − média(y))²]
```

### Cenários históricos

O modelo calcula a média de depósitos, retiradas e taxas, além da média dos retornos brutos mensais (ativos + câmbio divididos pelo saldo inicial positivo). O choque é o maior valor entre 0,02 e o desvio-padrão populacional desses retornos. O cenário adverso usa a média menos o choque (limitado a −100%); continuidade usa a média; favorável usa a média mais o choque.

```
Saldo(t+1) = max(0, Saldo(t) × (1 + retorno)
                   + aporte médio − resgate médio − taxa média)
```

Os horizontes apresentados são 3, 6 e 12 meses. Não há probabilidade associada aos cenários, atualização de mercado ou garantia de desempenho futuro.

### Laboratório financeiro

O simulador aceita saldo inicial, movimento líquido mensal, retorno anual hipotético, custo mensal e prazo de 1 a 30 anos. O retorno mensal equivalente é (1 + retorno anual)^(1/12) − 1. O saldo é limitado a zero; o modelo não considera dívidas, tributação ou inflação explicitamente. Metas financeiras são registradas e acompanhadas localmente, sem transferir recursos.

---

<a name="lina"></a>

## 11 · Assistente Lina e educação financeira

A Lina utiliza um motor contextual baseado em regras, normalização de texto, reconhecimento de assuntos e períodos. As respostas são montadas dinamicamente com os resultados do extrato. Ela não é um modelo de linguagem generativo nem um intérprete humano.

A assistente pode responder perguntas sobre ganhos, perdas, taxas, depósitos, retiradas, dólar e comparações. Também oferece ações de geração de documentos e navegação. Os níveis iniciante, intermediário e especialista modificam o detalhamento das explicações.

### Fluxo de atendimento

1. Receber a pergunta e verificar o estado do atendimento.
2. Validar o usuário, a carteira e a disponibilidade do extrato.
3. Normalizar a mensagem e verificar o código de conduta.
4. Identificar mês e assunto, recuperar contexto e construir a explicação.
5. Apresentar texto e ações disponíveis. Se houver linguagem ofensiva, suspender a conversa e oferecer reinício ou encerramento.

O filtro utiliza padrões conhecidos; pode apresentar falsos positivos e falsos negativos. Perguntas não reconhecidas podem receber orientações genéricas. Não há microfone, áudio, síntese de voz ou Libras na versão 5.3.

### Biblioteca educativa

Conceitos organizados por fundamentos, economia, investimentos, riscos, custos/análise e governança. Cada página reúne definição, história, autoria quando documentada, exemplo prático e referência de aprofundamento. A plataforma oferece pesquisa, favoritos, trilhas e quizzes com feedback. O conteúdo é educativo e deve ser revisto por especialistas antes de uso comercial.

---

<a name="interface"></a>

## 12 · Interface, responsividade e acessibilidade

A identidade visual utiliza a paleta institucional abaixo, tipografia CSS Manrope e Inter com alternativas do sistema, cartões e menus agrupados. O menu lateral torna-se retrátil em telas menores; tabelas têm rolagem independente e gráficos dispõem de seleção de valores por toque.

- Azul profundo #142B3B
- Creme #F5EFE5
- Dourado #D9AE7E
- Verde #329B7A
- Coral #D66D65
- Cinza azulado #6B7A86
- Branco #FFFFFF

O menu de acessibilidade oferece texto maior, alto contraste, tema escuro experimental, nível de explicação da Lina e tour guiado. Há navegação por teclado em componentes interativos, mas não foi realizada auditoria formal de conformidade WCAG. A compatibilidade física com todos os modelos de Android e iPhone não está certificada.

![Tela de entrada · versão 5.3](docs-lume-assets/entrada-mobile.png)

Tela de entrada · versão 5.3

![Dashboard · versão 5.3](docs-lume-assets/dashboard-mobile.png)

Dashboard · versão 5.3

---

<a name="testes"></a>

## 13 · Testes e evidências

Em 04/12/2026, foram reexecutados os scripts de validação da versão 5.3 em Chromium com Playwright e a conciliação financeira em Node.js. Os testes abaixo são evidências desta revisão, não uma certificação de segurança ou qualidade de produção.

| Teste executado | Resultado observado |
| --- | --- |
| Sintaxe JavaScript (node --check) | Aprovado. |
| Conciliação dos 60 extratos | 60/60 sem diferença em centavos. |
| Navegação do investidor | 14 telas, 6 categorias. |
| Navegação do assessor | 14 telas, 6 categorias. |
| Navegação administrativa | 9 telas, 5 categorias. |
| Dashboard em 390, 430, 768 e 1440 px | Quatro larguras aprovadas; verificação de largura da página. |
| Mobile 390 px | Seleção do gráfico, acesso ao relatório e chat. |
| Download mobile | Arquivos PDF e DOCX gerados com nomes esperados. |
| Remoção de voz e Libras | Verificação de ausência dos controles nos fluxos navegados. |
| Erros JavaScript | Nenhum registrado nos testes reexecutados. |

### Testes manuais recomendados antes da entrega

Executar em Chrome Android e Safari iOS físicos; abrir os documentos gerados em leitores diferentes; verificar o compartilhamento de arquivo; testar CSV inválido, duplicado e incompleto; revogar vínculo no administrador e tentar consultar como assessor; testar a restauração da demo; validar os links públicos em janela anônima. A documentação não afirma que esses testes adicionais foram reexecutados nesta revisão.

### Identificação do artefato validado

Arquivo de referência: `lume-v5.3/index.html` · 592.721 bytes. O pacote ZIP de distribuição contém um único index.html.

```
SHA-256: 57d46c47a464cb3062bc71120ee1ccdbad5fe0cc24eae9980276bc894cc97a26
```

---

<a name="licencas"></a>

## 14 · Tecnologias, terceiros e licenças

A demo usa HTML5, CSS3, JavaScript, SVG e APIs nativas de navegador: Canvas, File, Blob, Object URLs, Intl e Web Share. Utiliza os formatos PDF, Office Open XML, CSV e ZIP/CRC32. Não há dependências JavaScript externas carregadas nem fontes baixadas pelo arquivo HTML.

| Componente | Uso | Licença / referência |
| --- | --- | --- |
| Manrope | Família tipográfica referenciada no CSS, sem arquivos distribuídos. | SIL OFL 1.1 · [Repositório](https://github.com/davelab6/manrope) |
| Inter | Família tipográfica referenciada no CSS, sem arquivos distribuídos. | SIL OFL 1.1 · [Licença](https://github.com/rsms/inter/blob/master/LICENSE.txt) |
| Playwright | Automação de testes; não distribuído na demo. | Apache 2.0 · [Licença](https://github.com/microsoft/playwright/blob/main/LICENSE) |
| Chromium | Navegador utilizado nos testes; não distribuído na demo. | BSD de 3 cláusulas e licenças de componentes · [Licença principal](https://chromium.googlesource.com/chromium/src/+/main/LICENSE) |
| Git / GitHub Pages | Versionamento e hospedagem estática. | Git: GPL-2.0; hospedagem sujeita aos [termos do GitHub](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service). |
| Lina | Imagens da referência visual incorporadas em HTML. | Autoria/licença específica não comprovadas; confirmar autorização antes de distribuir. |
| Ícones SVG e código LUME | Elementos incorporados; autoria de cada ícone não documentada. | Licença geral do projeto e eventual origem de ícones devem ser verificadas. |

### Referências educativas existentes na aplicação

As fontes são links de aprofundamento, não bibliotecas de software nem licenças para reprodução integral de conteúdo. A revisão não certifica a exatidão histórica de todos os verbetes.

- [Banco Central do Brasil — Glossário](https://www.bcb.gov.br/acessoinformacao/glossario)
- [Investor.gov — Glossário](https://www.investor.gov/introduction-investing/investing-basics/glossary)
- [Library of Congress — História da contabilidade](https://guides.loc.gov/history-of-accounting/practice/early-history)
- [Cambridge University Press — Juros compostos](https://www.cambridge.org/core/journals/british-actuarial-journal/article/emergence-of-compound-interest/799CB1D40CDD46F3010767BFC60F24DB)
- [Columbia University Press — História das bolsas](https://cup.columbia.edu/book/the-worlds-first-stock-exchange/9780231537322/)
- [S&P Dow Jones Indices — História do Dow](https://www.spglobal.com/spdji/en/education/article/130-years-of-stewardship-the-evolution-of-the-dow/)

As licenças de Manrope, Inter e Playwright foram conferidas nos repositórios indicados nesta revisão. As imagens da Lina e a licença do projeto permanecem pendentes de confirmação pelos responsáveis.

---

<a name="seguranca"></a>

## 15 · Segurança, privacidade e limitações

> **Ambiente demonstrativo.** Os dados e regras estão no código cliente e podem ser inspecionados ou alterados pelas ferramentas do navegador. A demo não deve ser usada para dados financeiros reais, autenticação real ou controle de acesso sensível.

| Limitação | Impacto / evolução necessária |
| --- | --- |
| Autenticação local e permissões simuladas | Implementar identidade, sessão segura e autorização no servidor. |
| Sem banco remoto | Persistência, backups, isolamento por cliente e políticas de retenção. |
| Dados fictícios e agregados | Conectar fontes autorizadas; suportar posições individuais, datas de fluxo e cotações reais. |
| Cálculo simplificado | Validar metodologia, considerar câmbio por evento e medidas de rentabilidade adequadas. |
| Importador limitado a CSV simples | Parser robusto, mapeamento de formatos, PDF/XLSX e revisão de inconsistências. |
| Lina baseada em regras | Melhorar interpretação de linguagem; eventual IA generativa com credenciais protegidas no servidor. |
| Sem envio automático de e-mail | Integração autorizada com provedor e controle de consentimento. |
| Simulações determinísticas | Não representam previsões probabilísticas nem recomendações. |
| Acessibilidade experimental | Auditoria WCAG, testes assistivos e validação com usuários. |
| Logs temporários | Trilha de auditoria persistente, controles de integridade e monitoramento. |

Uma implantação real exige revisão de segurança, privacidade e proteção de dados, incluindo minimização, criptografia, segregação, acesso auditável, políticas de retenção, monitoramento e avaliação jurídica conforme a finalidade do tratamento. Não há alegação de conformidade regulatória ou certificação na versão demonstrativa.

---

<a name="roadmap"></a>

## 16 · Evolução e entrega

O produto atual demonstra a proposta ponta a ponta: acesso livre, análise financeira reconciliada, relatórios explicativos, educação e planejamento. As próximas etapas de engenharia devem priorizar a confiabilidade e a segurança antes de conectar informações reais.

| Prioridade | Evolução proposta |
| --- | --- |
| P0 · Produção segura | Back-end, banco persistente, autenticação, autorização real, auditoria e testes de segurança. |
| P1 · Ingestão e cálculo | Importação robusta de formatos, cotações por evento, identificação dos ativos e validação financeira. |
| P1 · Qualidade de produto | Testes entre navegadores, acessibilidade formal, melhoria de desempenho e validação com usuários iniciantes. |
| P2 · Assistente e integrações | IA generativa com contexto autorizado, respostas rastreáveis, proteção contra vazamento de dados e revisão humana. |

O endereço público da demo e da documentação deve ser verificado após publicação. O arquivo de documentação é independente: pode ser hospedado junto à demo sem alterar o index.html principal.

LUME — Seu dinheiro tem uma história. Entenda cada capítulo.

---

Documentação da versão demonstrativa LUME 5.3 · Não constitui recomendação financeira.
