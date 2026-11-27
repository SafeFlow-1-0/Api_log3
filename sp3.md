# 📌 SafeFlow — Sprint 03 | Entrega Final

![Sprint](https://img.shields.io/badge/Sprint-03-purple)
![Versão](https://img.shields.io/badge/Versão-BUILD--01.3-blue)
![Ano](https://img.shields.io/badge/Ano-2026-blue)
![Entrega](https://img.shields.io/badge/Entrega-Documentação%20Consolidada-green)

| Informação | Descrição |
|---|---|
| Instituição | Fatec São José dos Campos |
| Curso | Logística — 3º semestre |
| Projeto | SafeFlow |
| Entrega final | 27/11/2026 |
| Feira de Soluções | 03/12/2026 |
| Versão oficial do aplicativo | BUILD-01.3 |

---

## 🎯 Objetivo da Sprint 03

Consolidar o desenvolvimento do SafeFlow, integrando os resultados obtidos durante as três Sprints em uma solução tecnológica de apoio à análise e ao planejamento das fiscalizações do IPEM-SP.

A proposta utiliza dados históricos, inteligência geográfica, indicadores de desempenho e conceitos de Pesquisa Operacional para auxiliar a tomada de decisões logísticas.

---

## 📅 Evolução do Projeto

| Sprint | Principais entregas |
|---|---|
| Sprint 01 | Tratamento, padronização e análise dos dados históricos |
| Sprint 02 | Geocodificação, mapa interativo e estudos de deslocamento |
| Sprint 03 | Consolidação do sistema, aplicativo Windows, documentação e apresentação final |

---

## 🔑 User Stories (Backlog do MVP)

| Rank | Prioridade | Pergunta | User Story | Estimativa |
|------|------------|----------|------------|------------|
| 16 | Alta | Qual é a melhor distribuição das fiscalizações entre as equipes? | Como planejador, quero agrupar e distribuir as fiscalizações para reduzir deslocamentos e melhorar a utilização das equipes. | 16h |
| 17 | Alta | Qual é a melhor sequência de visitas para cada equipe? | Como planejador, quero gerar roteiros otimizados para reduzir quilômetros e tempo de deslocamento. | 20h |
| 18 | Alta | Como equilibrar a carga de trabalho no cenário otimizado? | Como gestor, quero distribuir as atividades considerando visitas, instrumentos, tempo e deslocamento para evitar desequilíbrios. | 10h |
| 19 | Média | Como diferentes cenários afetam o planejamento das equipes? | Como planejador, quero simular mudanças na quantidade de equipes, capacidade e restrições para avaliar alternativas operacionais. | 12h |
| 20 | Alta | Quais ganhos são obtidos ao comparar os cenários histórico e otimizado? | Como gestor, quero comparar distância, tempo, carga, cobertura e atendimentos para avaliar os benefícios e as limitações da otimização. | 16h |

### 📌 Resumo da Sprint 03

| Indicador | Planejamento |
|-----------|--------------|
| Entrega prevista | 27/11/2026 |
| User Stories planejadas | 5 |
| Prioridade alta | 4 |
| Prioridade média | 1 |
| Esforço total estimado | 74 horas |
| Objetivo da entrega | Otimização, comparação e validação final |

> As estimativas representam o esforço total previsto da equipe e poderão ser revisadas durante a execução.

---

## 🖥️ Solução Desenvolvida

O SafeFlow reúne diferentes recursos tecnológicos em uma solução integrada:

- Tratamento e padronização dos dados históricos;
- Dashboards interativos em Power BI;
- Geocodificação dos endereços;
- Mapa interativo das fiscalizações;
- Filtros por fiscal, município e endereço;
- Consultas por raio e tempo de deslocamento;
- Estimativas de distâncias rodoviárias;
- Estudos experimentais de roteirização;
- Sistema web;
- Aplicativo Windows;
- Documentação técnica e acadêmica.

---

## 🔄 Arquitetura da Solução

```mermaid
flowchart TD
    A[Base Histórica IPEM-SP] --> B[Tratamento de Dados]
    B --> C[Base Tratada]
    C --> D[Power BI]
    C --> E[Geocodificação]
    E --> F[Mapa Interativo]
    E --> G[TomTom Routing API]
    G --> H[Distâncias e Tempos]
    H --> I[Estudos de Roteirização]
    F --> J[Sistema Web]
    F --> K[Aplicativo Windows]
    D --> L[Análise Logística]
    I --> L
    J --> L
    K --> L
```

---

## 📈 Resultados Consolidados

| Indicador | Resultado |
|---|---:|
| Registros históricos | 23.395 |
| Ano da base histórica | 2018 |
| Dias históricos analisados | 235 |
| Marcas temporais distintas | 19.501 |
| RLDs históricos | 800 |
| Locais geocodificados Classe A | 1.583 |
| Relações sede–destino calculadas | 1.583 |
| Relações sinalizadas para revisão | 18 |
| Pares preparados para estudos experimentais | 9.910 |

Os resultados representam o universo histórico tratado e os estudos técnicos desenvolvidos durante o projeto.

---

## 📊 Power BI

O dashboard permite analisar os dados históricos das fiscalizações, facilitando a identificação de padrões, demandas e características da operação.

### Recursos analíticos

- Distribuição das fiscalizações;
- Análise por município;
- Indicadores históricos;
- Distribuição das equipes;
- Análise da demanda;
- Visualização dos resultados;
- Filtros interativos.

### Acesso

[📥 Acessar o Power BI oficial](https://drive.google.com/file/d/1VRXdlYqfLO1AmnfRQTEIjpVbqUW_ApFe/view)

---

## 🗺️ Mapa Interativo

O mapa SafeFlow foi desenvolvido para representar geograficamente os locais de fiscalização e facilitar a análise dos deslocamentos.

### Funcionalidades

- Visualização dos pontos históricos;
- Filtros por fiscal;
- Filtros por município;
- Pesquisa por endereço;
- Consultas por raio;
- Consultas por tempo de deslocamento;
- Informações geográficas;
- Consulta do histórico;
- Estudos de planejamento de rotas.

### Tecnologias cartográficas

- Leaflet;
- OpenStreetMap;
- GeoJSON;
- Nominatim;
- TomTom Routing API.

---

## 💻 Aplicativo SafeFlow — BUILD-01.3

A versão oficial do aplicativo Windows integra a solução cartográfica desenvolvida durante o projeto.

### Arquivos da distribuição

| Arquivo | Finalidade |
|---|---|
| SafeFlow_Setup.exe | Instalador oficial |
| SafeFlow_Setup.sha256 | Verificação de integridade |
| COMPILACAO.log | Registro da compilação |
| SafeFlow.iss | Configuração do instalador |
| SafeFlow.ico | Identidade visual do aplicativo |

### Download

[📥 Acessar BUILD-01.3 oficial](https://drive.google.com/drive/folders/1tVysGHTRaCsPXDw_-EyeBshikftG5Y92)

### Instalação

1. Baixar os arquivos oficiais.
2. Verificar a integridade do instalador.
3. Executar o instalador em ambiente autorizado.
4. Seguir as instruções de instalação.
5. Abrir o aplicativo SafeFlow.
6. Conferir o mapa e suas funcionalidades.

### Verificação de integridade

```powershell
Get-FileHash .\SafeFlow_Setup.exe -Algorithm SHA256
```

Comparar o resultado com o conteúdo do arquivo SafeFlow_Setup.sha256.

---

## 🌐 Sistema Web

A interface web do SafeFlow foi desenvolvida utilizando HTML, CSS e JavaScript, permitindo a visualização interativa das informações geográficas.

O projeto também contempla a demonstração da interface em dispositivo móvel.

A disponibilidade de uma URL pública de produção não foi confirmada.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Tratamento e processamento dos dados |
| Pandas | Organização da base histórica |
| Power BI | Dashboards e indicadores |
| HTML | Estrutura da interface |
| CSS | Identidade visual |
| JavaScript | Interatividade |
| Leaflet | Visualização cartográfica |
| GeoJSON | Representação geográfica |
| OpenStreetMap | Base cartográfica |
| Nominatim | Geocodificação |
| TomTom | Validação geográfica e roteamento |
| Inno Setup | Empacotamento do aplicativo |
| GitHub | Versionamento e documentação |
| Jira | Gerenciamento das atividades |

---

## 🎬 Vídeo Oficial da Entrega Final

O vídeo apresenta o desenvolvimento do SafeFlow, suas funcionalidades, os resultados obtidos e as contribuições dos integrantes da equipe.

[![Apresentação Final SafeFlow](https://img.youtube.com/vi/d1X9CzQz-r8/hqdefault.jpg)](https://youtu.be/d1X9CzQz-r8)

▶️ [Assistir à apresentação completa](https://youtu.be/d1X9CzQz-r8)

---

## 📂 Documentação Oficial

Todos os documentos complementares da entrega final estão centralizados no Google Drive.

| Documento | Acesso |
|---|---|
| 📄 Relatório Final ABNT | [Acessar](https://docs.google.com/document/d/1FDWPGlIZEPUyMjx6lgEoUVNSCaGWIzrZ/edit) |
| 📚 Manual do Sistema | [Acessar](https://docs.google.com/document/d/13SjOpO0C0v_52XLB0zIsi37Y6JHtsAuCyVtY8mSqPck/edit) |
| 🧪 Evidências Técnicas | [Acessar](https://docs.google.com/document/d/1lnIYDEQzOptbC2dCqRSoumVz49nIPH-7arbCa-0USYQ/edit) |
| ✅ Checklist Final | [Acessar](https://docs.google.com/document/d/1uiFvAS9-MtGIgbDnRrle2_jVoUl_R7Ys8GSUL6vYLng/edit) |
| 📊 Power BI | [Acessar](https://drive.google.com/file/d/1VRXdlYqfLO1AmnfRQTEIjpVbqUW_ApFe/view) |
| 💻 Aplicativo Oficial | [Acessar](https://drive.google.com/drive/folders/1tVysGHTRaCsPXDw_-EyeBshikftG5Y92) |
| 📁 Base de Dados Tratada | [Acessar](https://drive.google.com/file/d/1Z9dH3qQYz7BBPF9M3ekI1UL9hyd9aziL/view) |
| 🐍 Script de Tratamento | [Acessar](https://drive.google.com/file/d/1sFXBgfAKpqNAACoVD1Z5U5IqWr4g6i7i/view) |
| 🎬 Vídeo Final | [Assistir](https://youtu.be/d1X9CzQz-r8) |

### Pasta completa da entrega

[📁 SafeFlow — Documentação para o Professor](https://drive.google.com/drive/folders/1qonYbw8nTXEw7g6FmNxerU96_DtjEK6u)

O acesso aos documentos depende das permissões configuradas no Google Drive.

---

## 👥 Equipe de Desenvolvimento

| Integrante | Principais contribuições |
|---|---|
| Ana Clara Dias | GitHub, documentação e design |
| Kauan Souza | Mapa, geocodificação e desenvolvimento do sistema |
| Davi Pais | Power BI e indicadores |
| Vitor Amaral | Power BI e análise de dados |
| Mariana Leal | Relatórios, Jira e design |

O desenvolvimento foi realizado de maneira colaborativa, integrando as competências dos integrantes da equipe.

---

## ✅ Controle de Qualidade e Entregáveis

- [x] Tratamento da base histórica
- [x] Disponibilização do Power BI
- [x] Desenvolvimento do mapa interativo
- [x] Geocodificação dos locais Classe A
- [x] Cálculo das relações sede–destino
- [x] Disponibilização da BUILD-01.3
- [x] Disponibilização do relatório final
- [x] Consolidação da documentação complementar
- [x] Disponibilização do manual do sistema
- [x] Publicação do vídeo final
- [ ] Verificação final da integridade SHA-256
- [ ] Validação da instalação em equipamento de apresentação
- [ ] Validação física da demonstração móvel
- [ ] Conferência de acesso aos documentos pelo professor
- [ ] Inserção das capturas finais no relatório
- [ ] Homologação integral dos resultados de otimização

---

## ⚠️ Limitações e Considerações Técnicas

O SafeFlow constitui uma solução acadêmica de apoio à análise e ao planejamento logístico.

As estimativas de deslocamento não representam necessariamente os tempos efetivamente realizados pelas equipes.

Os estudos de roteirização possuem caráter experimental, não sendo possível declarar ganhos operacionais sem validação comparativa adequada.

A conclusão da entrega documental não representa homologação integral das User Stories de otimização.

A utilização operacional da solução depende de validação pelo IPEM-SP.

---

## 🎓 Feira de Soluções

**Data: 03/12/2026**

A apresentação final contempla:

- Contextualização do problema;
- Demonstração dos dashboards;
- Apresentação do mapa interativo;
- Demonstração do aplicativo Windows;
- Apresentação da interface web;
- Resultados e indicadores;
- Limitações e possibilidades de evolução.

---

## 🏁 Considerações Finais

O desenvolvimento do SafeFlow possibilitou a integração de conhecimentos de logística, análise de dados, tecnologia e Pesquisa Operacional.

Ao longo das três Sprints, a equipe desenvolveu recursos que transformam dados históricos em informações visualmente acessíveis, contribuindo para a compreensão das fiscalizações e para estudos de planejamento logístico.

A entrega final consolida os resultados acadêmicos, a documentação e as ferramentas desenvolvidas durante o semestre.

---

<div align="center">

# SAFEFLOW

**Transformando dados em inteligência logística.**

Fatec São José dos Campos

Logística — 3º semestre — 2026

</div>
