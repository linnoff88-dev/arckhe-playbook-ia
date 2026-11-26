ï»¿# AI Consulting Playbook - Plataforma de Aprendizado Interativa

## VisêÂ£o Geral do Projeto
- **Nome**: AI Consulting Playbook
- **Objetivo**: Transformar 15 capêÂ­tulos de conhecimento em consultoria de IA em uma experiêÂªncia de aprendizado imersiva e interativa
- **Recursos**:
  - ê°Å¸âÅ¡ 15 capêÂ­tulos abrangentes com trilhas de aprendizado estruturadas
  - ê°Å¸Å½Â¯ ExercêÂ­cios interativos e quizzes
  - ê°Å¸âÅ  Acompanhamento de progresso com gamificaêÂ§êÂ£o
  - ê°Å¸Â¤â AI Coach - mentor virtual
  - ê°Å¸âÂ Ferramentas de anotaêÂ§êÂµes e reflexêÂ£o
  - ê°Å¸Ââ  Sistema de conquistas com pontos e badges
  - ê°Å¸âÂ± Design responsivo com modo foco
  - ê°Å¸âÂ¾ Armazenamento local para persistêÂªncia de progresso

## URLs
- **AplicaêÂ§êÂ£o Ativa**: https://3000-ipxioi0x16zdyte00malr-d0b9e1e2.sandbox.novita.ai/
- **RepositêÂ³rio GitHub**: https://github.com/Drfiya/Playbook

## Recursos Principais

### ê°Å¸ââ Sistema de NavegaêÂ§êÂ£o por CapêÂ­tulos
- **15 MêÂ³dulos de Aprendizado**: Cada capêÂ­tulo do AI Consulting Playbook transformado em um mêÂ³dulo interativo
- **Desbloqueio Progressivo**: CapêÂ­tulos desbloqueiam sequencialmente para garantir conhecimento fundamental
- **ConteêÂºdo Multi-SeêÂ§êÂ£o**: Cada capêÂ­tulo dividido em seêÂ§êÂµes digestêÂ­veis
- **Principais Aprendizados**: Objetivos de aprendizado claros para cada mêÂ³dulo

### ê°Å¸Å½Â® Componentes de Aprendizado Interativo

#### ExercêÂ­cios (3 Tipos)
1. **ExercêÂ­cios de AvaliaêÂ§êÂ£o**: Pratique avaliar clientes usando frameworks
2. **ExercêÂ­cios de Escrita**: Elabore declaraêÂ§êÂµes de posicionamento e propostas
3. **SimulaêÂ§êÂµes de Role-Play**: Pratique chamadas de descoberta e apresentaêÂ§êÂµes

#### Quizzes
- QuestêÂµes de mêÂºltipla escolha com explicaêÂ§êÂµes
- 80% de pontuaêÂ§êÂ£o necessêÂ¡ria para completar o capêÂ­tulo
- Feedback imediato com reforêÂ§o de aprendizado

#### Prompts de ReflexêÂ£o
- Perguntas instigantes para internalizar conceitos
- CenêÂ¡rios de aplicaêÂ§êÂ£o pessoal

### ê°Å¸âÅ  Progresso e GamificaêÂ§êÂ£o

#### Acompanhamento de Progresso
- Porcentagem de conclusêÂ£o geral do curso
- Indicadores de progresso capêÂ­tulo por capêÂ­tulo
- Rastreamento de conclusêÂ£o de seêÂ§êÂµes
- Status de conclusêÂ£o de exercêÂ­cios

#### Sistema de Pontos e Conquistas
- **Pontos**: Ganhe 100-250 pontos por exercêÂ­cio
- **Badges**:
  - Aprendiz (0-499 pontos)
  - Estrela em AscensêÂ£o (500-999 pontos)
  - Consultor SêÂªnior (1000-1999 pontos)
  - Consultor Master (2000+ pontos)
- **SequêÂªncias de Aprendizado**: Acompanhe dias consecutivos de aprendizado

### ê°Å¸Â¤â AI Coach - Mentor Virtual
- **OrientaêÂ§êÂ£o Contextual**: Fornece dicas especêÂ­ficas por capêÂ­tulo
- **AêÂ§êÂµes RêÂ¡pidas**: Perguntas de ajuda prêÂ©-formatadas
- **Sistema de Encorajamento**: Mensagens motivacionais baseadas no progresso
- **Disponibilidade 24/7**: Assistente sempre disponêÂ­vel no canto da tela

### ê°Å¸Å½Â¯ Recursos Inteligentes

#### Modo Foco
- Ambiente de leitura sem distraêÂ§êÂµes
- Esconde barra lateral e AI Coach
- ConteêÂºdo centralizado para melhor concentraêÂ§êÂ£o

#### Tooltips Contextuais
- Destaque texto para obter definiêÂ§êÂµes
- ConexêÂµes entre capêÂ­tulos
- ExibiêÂ§êÂ£o de conceitos relacionados

#### Funcionalidade de ExportaêÂ§êÂ£o
- Download do resumo de progresso como PDF
- Exportar notas e reflexêÂµes
- Certificado de conclusêÂ£o (quando todos os capêÂ­tulos forem concluêÂ­dos)

## Arquitetura de Dados

### Estrutura de Dados dos CapêÂ­tulos
```javascript
{
  id: number,
  title: string,
  subtitle: string,
  icon: string,
  duration: string,
  keyTakeaways: string[],
  overview: string,
  sections: Section[],
  exercises: Exercise[],
  quiz: Question[],
  reflection: string
}
```

### ServiêÂ§os de Armazenamento
- **Local Storage**: Acompanhamento de progresso, notas e preferêÂªncias do usuêÂ¡rio
- **Session Storage**: Gerenciamento de estado temporêÂ¡rio
- **IndexedDB**: (Futuro) Capacidade offline e armazenamento de grandes dados

### Modelo de Dados de Progresso
- Status de conclusêÂ£o do capêÂ­tulo
- Array de seêÂ§êÂµes lidas
- Array de exercêÂ­cios completados
- PontuaêÂ§êÂµes de quizzes
- Notas por capêÂ­tulo
- Total de pontos ganhos
- Conquistas desbloqueadas

## Guia do UsuêÂ¡rio

### ComeêÂ§ando
1. **VisêÂ£o do Dashboard**: Comece no dashboard principal mostrando todos os 15 capêÂ­tulos
2. **Inicie o Aprendizado**: Clique no CapêÂ­tulo 1 para iniciar sua jornada
3. **Leia as SeêÂ§êÂµes**: Trabalhe em cada seêÂ§êÂ£o sistematicamente
4. **Complete os ExercêÂ­cios**: Aplique conceitos atravêÂ©s de exercêÂ­cios interativos
5. **FaêÂ§a os Quizzes**: Teste seu conhecimento com quizzes de capêÂ­tulo
6. **Acompanhe o Progresso**: Monitore seu avanêÂ§o atravêÂ©s do rastreador na barra lateral

### Dicas de NavegaêÂ§êÂ£o
- Use o **Modo Foco** para leitura sem distraêÂ§êÂµes
- Clique no êÂ­cone do **AI Coach** para ajuda instantêÂ¢nea
- **Marque** seêÂ§êÂµes importantes para revisêÂ£o posterior
- Use **atalhos de teclado** (em breve):
  - `Space` - PrêÂ³xima seêÂ§êÂ£o
  - `Shift+Space` - SeêÂ§êÂ£o anterior
  - `F` - Alternar modo foco

### Trilha de Aprendizado
1. **Fundamentos** (CapêÂ­tulos 1-3): Posicionamento central e descoberta
2. **Habilidades** (CapêÂ­tulos 4-7): PrecificaêÂ§êÂ£o, comunicaêÂ§êÂ£o e auditorias
3. **AvanêÂ§ado** (CapêÂ­tulos 8-11): TêÂ©cnicas especializadas e frameworks
4. **Maestria** (CapêÂ­tulos 12-15): Tornando-se insubstituêÂ­vel e escalando

## Stack TêÂ©cnico
- **Frontend**: React 18 + TypeScript
- **EstilizaêÂ§êÂ£o**: Tailwind CSS com tema customizado
- **Ferramenta de Build**: Vite
- **Gerenciamento de Estado**: React hooks + Local Storage
- **êÂcones**: Font Awesome 6
- **Deployment**: Gerenciador de processos PM2

## Deployment
- **Plataforma**: Servidor de desenvolvimento local
- **Status**: ê¢Åâ¦ Ativo
- **Tech Stack**: React + Vite + Tailwind CSS
- **êÅ¡ltima AtualizaêÂ§êÂ£o**: Novembro 2025

## Recursos Atualmente Completos ê¢Åâ¦
- Estrutura completa de conteêÂºdo de 15 capêÂ­tulos com modelo de dados
- **Sistema de conteêÂºdo rich text** com formataêÂ§êÂ£o estilo markdown
- **Todos os 15 capêÂ­tulos completos** com conteêÂºdo completo extraêÂ­do (mêÂºltiplas seêÂ§êÂµes detalhadas)
- Dashboard interativo com visualizaêÂ§êÂ£o de progresso
- VisualizaêÂ§êÂ£o de capêÂ­tulo com navegaêÂ§êÂ£o multi-seêÂ§êÂ£o
- Sistema de exercêÂ­cios com 3 tipos de atividades
- Funcionalidade de quiz com pontuaêÂ§êÂ£o
- Acompanhamento de progresso com persistêÂªncia em local storage
- Assistente virtual AI Coach
- Sistema de conquistas/badges
- Modo foco para aprendizado sem distraêÂ§êÂµes
- Design responsivo para todos os dispositivos
- Capacidade de fazer anotaêÂ§êÂµes por capêÂ­tulo
- **FormataêÂ§êÂ£o de conteêÂºdo**: Negrito, itêÂ¡lico, cabeêÂ§alhos, listas, callouts, checklists
- **IntegraêÂ§êÂ£o de vêÂ­deo**: VêÂ­deos Loom incorporados para cada capêÂ­tulo

## Recursos Ainda NêÂ£o Implementados ê°Å¸Å¡Â§
- Funcionalidade de exportaêÂ§êÂ£o PDF
- Atalhos de teclado
- Toggle de modo escuro
- Busca em todo o conteêÂºdo
- Sistema de marcadores
- Compartilhamento social de conquistas
- GeraêÂ§êÂ£o de certificados
- API backend para sincronizaêÂ§êÂ£o na nuvem
- VersêÂ£o de aplicativo mêÂ³vel
- Recursos de aprendizado colaborativo

## PrêÂ³ximos Passos Recomendados ê°Å¸ââ¹
1. **Aprimoramento de ConteêÂºdo**: Adicionar tabelas, diagramas e elementos visuais dos documentos originais
2. **IntegraêÂ§êÂ£o Backend**: Construir API para contas de usuêÂ¡rio e sincronizaêÂ§êÂ£o de progresso na nuvem
3. **Analytics AvanêÂ§ado**: Rastrear padrêÂµes de aprendizado e fornecer recomendaêÂ§êÂµes personalizadas
4. **Recursos de Comunidade**: Adicionar fêÂ³runs de discussêÂ£o ou aprendizado entre pares
5. **OtimizaêÂ§êÂ£o Mobile**: Criar PWA ou aplicativos mêÂ³veis nativos
6. **Sistema de CertificaêÂ§êÂ£o**: Implementar certificaêÂ§êÂ£o formal ao concluir o curso
7. **AtualizaêÂ§êÂµes de ConteêÂºdo**: AtualizaêÂ§êÂµes regulares com novas tendêÂªncias de consultoria de IA
8. **IntegraêÂ§êÂ£o**: Conectar com ferramentas e plataformas reais de consultoria

### Como Adicionar Mais ConteêÂºdo

A aplicaêÂ§êÂ£o foi projetada para aceitar facilmente conteêÂºdo completo de capêÂ­tulos. Veja **`CONTENT_UPDATE_GUIDE.md`** para:
- InstruêÂ§êÂµes passo a passo para adicionar conteêÂºdo de capêÂ­tulos
- Diretrizes de formataêÂ§êÂ£o para rich text
- Exemplos de estrutura de conteêÂºdo
- Procedimentos de teste

**Status Atual**: Todos os 15 capêÂ­tulos possuem conteêÂºdo completo extraêÂ­do dos arquivos DOCX originais.

## InstalaêÂ§êÂ£o e ConfiguraêÂ§êÂ£o

```bash
# Clone o repositêÂ³rio
git clone [repository-url]

# Instale as dependêÂªncias
cd webapp
npm install

# FaêÂ§a o build da aplicaêÂ§êÂ£o
npm run build

# Inicie a aplicaêÂ§êÂ£o
npm run serve

# Ou use PM2
pm2 start ecosystem.config.cjs
```

### Notas de ConfiguraêÂ§êÂ£o
- O `vite.config.js` inclui configuraêÂ§êÂ£o `preview.allowedHosts` para deployment em sandbox
- Atualize o array de hosts permitidos se fizer deploy em domêÂ­nios diferentes
- ConfiguraêÂ§êÂ£o atual suporta: `3000-ipxioi0x16zdyte00malr-d0b9e1e2.sandbox.novita.ai`

## VariêÂ¡veis de Ambiente
Atualmente nenhuma variêÂ¡vel de ambiente êÂ© necessêÂ¡ria. VersêÂµes futuras podem precisar:
- `VITE_API_URL` - Endpoint da API backend
- `VITE_AUTH_TOKEN` - Token de autenticaêÂ§êÂ£o
- `VITE_ANALYTICS_ID` - ID de rastreamento de analytics

## Contribuindo
Esta êÂ© uma plataforma educacional projetada para ajudar consultores a dominar habilidades de consultoria de IA. ContribuiêÂ§êÂµes para melhorias de conteêÂºdo e aprimoramento de recursos sêÂ£o bem-vindas.

## LicenêÂ§a
ProprietêÂ¡rio - Todos os direitos reservados

---

**ConstruêÂ­do com ê¢ÂÂ¤ê¯Â¸Â para Consultores de IA**

---

Projeto  - ARCKHÉe