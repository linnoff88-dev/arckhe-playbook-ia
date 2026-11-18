# AI Consulting Playbook - Plataforma de Aprendizado Interativa

## VisÃ£o Geral do Projeto
- **Nome**: AI Consulting Playbook
- **Objetivo**: Transformar 15 capÃ­tulos de conhecimento em consultoria de IA em uma experiÃªncia de aprendizado imersiva e interativa
- **Recursos**:
  - ðŸ“š 15 capÃ­tulos abrangentes com trilhas de aprendizado estruturadas
  - ðŸŽ¯ ExercÃ­cios interativos e quizzes
  - ðŸ“Š Acompanhamento de progresso com gamificaÃ§Ã£o
  - ðŸ¤– AI Coach - mentor virtual
  - ðŸ“ Ferramentas de anotaÃ§Ãµes e reflexÃ£o
  - ðŸ† Sistema de conquistas com pontos e badges
  - ðŸ“± Design responsivo com modo foco
  - ðŸ’¾ Armazenamento local para persistÃªncia de progresso

## URLs
- **AplicaÃ§Ã£o Ativa**: https://3000-ipxioi0x16zdyte00malr-d0b9e1e2.sandbox.novita.ai/
- **RepositÃ³rio GitHub**: https://github.com/Drfiya/Playbook

## Recursos Principais

### ðŸ“– Sistema de NavegaÃ§Ã£o por CapÃ­tulos
- **15 MÃ³dulos de Aprendizado**: Cada capÃ­tulo do AI Consulting Playbook transformado em um mÃ³dulo interativo
- **Desbloqueio Progressivo**: CapÃ­tulos desbloqueiam sequencialmente para garantir conhecimento fundamental
- **ConteÃºdo Multi-SeÃ§Ã£o**: Cada capÃ­tulo dividido em seÃ§Ãµes digestÃ­veis
- **Principais Aprendizados**: Objetivos de aprendizado claros para cada mÃ³dulo

### ðŸŽ® Componentes de Aprendizado Interativo

#### ExercÃ­cios (3 Tipos)
1. **ExercÃ­cios de AvaliaÃ§Ã£o**: Pratique avaliar clientes usando frameworks
2. **ExercÃ­cios de Escrita**: Elabore declaraÃ§Ãµes de posicionamento e propostas
3. **SimulaÃ§Ãµes de Role-Play**: Pratique chamadas de descoberta e apresentaÃ§Ãµes

#### Quizzes
- QuestÃµes de mÃºltipla escolha com explicaÃ§Ãµes
- 80% de pontuaÃ§Ã£o necessÃ¡ria para completar o capÃ­tulo
- Feedback imediato com reforÃ§o de aprendizado

#### Prompts de ReflexÃ£o
- Perguntas instigantes para internalizar conceitos
- CenÃ¡rios de aplicaÃ§Ã£o pessoal

### ðŸ“Š Progresso e GamificaÃ§Ã£o

#### Acompanhamento de Progresso
- Porcentagem de conclusÃ£o geral do curso
- Indicadores de progresso capÃ­tulo por capÃ­tulo
- Rastreamento de conclusÃ£o de seÃ§Ãµes
- Status de conclusÃ£o de exercÃ­cios

#### Sistema de Pontos e Conquistas
- **Pontos**: Ganhe 100-250 pontos por exercÃ­cio
- **Badges**:
  - Aprendiz (0-499 pontos)
  - Estrela em AscensÃ£o (500-999 pontos)
  - Consultor SÃªnior (1000-1999 pontos)
  - Consultor Master (2000+ pontos)
- **SequÃªncias de Aprendizado**: Acompanhe dias consecutivos de aprendizado

### ðŸ¤– AI Coach - Mentor Virtual
- **OrientaÃ§Ã£o Contextual**: Fornece dicas especÃ­ficas por capÃ­tulo
- **AÃ§Ãµes RÃ¡pidas**: Perguntas de ajuda prÃ©-formatadas
- **Sistema de Encorajamento**: Mensagens motivacionais baseadas no progresso
- **Disponibilidade 24/7**: Assistente sempre disponÃ­vel no canto da tela

### ðŸŽ¯ Recursos Inteligentes

#### Modo Foco
- Ambiente de leitura sem distraÃ§Ãµes
- Esconde barra lateral e AI Coach
- ConteÃºdo centralizado para melhor concentraÃ§Ã£o

#### Tooltips Contextuais
- Destaque texto para obter definiÃ§Ãµes
- ConexÃµes entre capÃ­tulos
- ExibiÃ§Ã£o de conceitos relacionados

#### Funcionalidade de ExportaÃ§Ã£o
- Download do resumo de progresso como PDF
- Exportar notas e reflexÃµes
- Certificado de conclusÃ£o (quando todos os capÃ­tulos forem concluÃ­dos)

## Arquitetura de Dados

### Estrutura de Dados dos CapÃ­tulos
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

### ServiÃ§os de Armazenamento
- **Local Storage**: Acompanhamento de progresso, notas e preferÃªncias do usuÃ¡rio
- **Session Storage**: Gerenciamento de estado temporÃ¡rio
- **IndexedDB**: (Futuro) Capacidade offline e armazenamento de grandes dados

### Modelo de Dados de Progresso
- Status de conclusÃ£o do capÃ­tulo
- Array de seÃ§Ãµes lidas
- Array de exercÃ­cios completados
- PontuaÃ§Ãµes de quizzes
- Notas por capÃ­tulo
- Total de pontos ganhos
- Conquistas desbloqueadas

## Guia do UsuÃ¡rio

### ComeÃ§ando
1. **VisÃ£o do Dashboard**: Comece no dashboard principal mostrando todos os 15 capÃ­tulos
2. **Inicie o Aprendizado**: Clique no CapÃ­tulo 1 para iniciar sua jornada
3. **Leia as SeÃ§Ãµes**: Trabalhe em cada seÃ§Ã£o sistematicamente
4. **Complete os ExercÃ­cios**: Aplique conceitos atravÃ©s de exercÃ­cios interativos
5. **FaÃ§a os Quizzes**: Teste seu conhecimento com quizzes de capÃ­tulo
6. **Acompanhe o Progresso**: Monitore seu avanÃ§o atravÃ©s do rastreador na barra lateral

### Dicas de NavegaÃ§Ã£o
- Use o **Modo Foco** para leitura sem distraÃ§Ãµes
- Clique no Ã­cone do **AI Coach** para ajuda instantÃ¢nea
- **Marque** seÃ§Ãµes importantes para revisÃ£o posterior
- Use **atalhos de teclado** (em breve):
  - `Space` - PrÃ³xima seÃ§Ã£o
  - `Shift+Space` - SeÃ§Ã£o anterior
  - `F` - Alternar modo foco

### Trilha de Aprendizado
1. **Fundamentos** (CapÃ­tulos 1-3): Posicionamento central e descoberta
2. **Habilidades** (CapÃ­tulos 4-7): PrecificaÃ§Ã£o, comunicaÃ§Ã£o e auditorias
3. **AvanÃ§ado** (CapÃ­tulos 8-11): TÃ©cnicas especializadas e frameworks
4. **Maestria** (CapÃ­tulos 12-15): Tornando-se insubstituÃ­vel e escalando

## Stack TÃ©cnico
- **Frontend**: React 18 + TypeScript
- **EstilizaÃ§Ã£o**: Tailwind CSS com tema customizado
- **Ferramenta de Build**: Vite
- **Gerenciamento de Estado**: React hooks + Local Storage
- **Ãcones**: Font Awesome 6
- **Deployment**: Gerenciador de processos PM2

## Deployment
- **Plataforma**: Servidor de desenvolvimento local
- **Status**: âœ… Ativo
- **Tech Stack**: React + Vite + Tailwind CSS
- **Ãšltima AtualizaÃ§Ã£o**: Novembro 2025

## Recursos Atualmente Completos âœ…
- Estrutura completa de conteÃºdo de 15 capÃ­tulos com modelo de dados
- **Sistema de conteÃºdo rich text** com formataÃ§Ã£o estilo markdown
- **Todos os 15 capÃ­tulos completos** com conteÃºdo completo extraÃ­do (mÃºltiplas seÃ§Ãµes detalhadas)
- Dashboard interativo com visualizaÃ§Ã£o de progresso
- VisualizaÃ§Ã£o de capÃ­tulo com navegaÃ§Ã£o multi-seÃ§Ã£o
- Sistema de exercÃ­cios com 3 tipos de atividades
- Funcionalidade de quiz com pontuaÃ§Ã£o
- Acompanhamento de progresso com persistÃªncia em local storage
- Assistente virtual AI Coach
- Sistema de conquistas/badges
- Modo foco para aprendizado sem distraÃ§Ãµes
- Design responsivo para todos os dispositivos
- Capacidade de fazer anotaÃ§Ãµes por capÃ­tulo
- **FormataÃ§Ã£o de conteÃºdo**: Negrito, itÃ¡lico, cabeÃ§alhos, listas, callouts, checklists
- **IntegraÃ§Ã£o de vÃ­deo**: VÃ­deos Loom incorporados para cada capÃ­tulo

## Recursos Ainda NÃ£o Implementados ðŸš§
- Funcionalidade de exportaÃ§Ã£o PDF
- Atalhos de teclado
- Toggle de modo escuro
- Busca em todo o conteÃºdo
- Sistema de marcadores
- Compartilhamento social de conquistas
- GeraÃ§Ã£o de certificados
- API backend para sincronizaÃ§Ã£o na nuvem
- VersÃ£o de aplicativo mÃ³vel
- Recursos de aprendizado colaborativo

## PrÃ³ximos Passos Recomendados ðŸ“‹
1. **Aprimoramento de ConteÃºdo**: Adicionar tabelas, diagramas e elementos visuais dos documentos originais
2. **IntegraÃ§Ã£o Backend**: Construir API para contas de usuÃ¡rio e sincronizaÃ§Ã£o de progresso na nuvem
3. **Analytics AvanÃ§ado**: Rastrear padrÃµes de aprendizado e fornecer recomendaÃ§Ãµes personalizadas
4. **Recursos de Comunidade**: Adicionar fÃ³runs de discussÃ£o ou aprendizado entre pares
5. **OtimizaÃ§Ã£o Mobile**: Criar PWA ou aplicativos mÃ³veis nativos
6. **Sistema de CertificaÃ§Ã£o**: Implementar certificaÃ§Ã£o formal ao concluir o curso
7. **AtualizaÃ§Ãµes de ConteÃºdo**: AtualizaÃ§Ãµes regulares com novas tendÃªncias de consultoria de IA
8. **IntegraÃ§Ã£o**: Conectar com ferramentas e plataformas reais de consultoria

### Como Adicionar Mais ConteÃºdo

A aplicaÃ§Ã£o foi projetada para aceitar facilmente conteÃºdo completo de capÃ­tulos. Veja **`CONTENT_UPDATE_GUIDE.md`** para:
- InstruÃ§Ãµes passo a passo para adicionar conteÃºdo de capÃ­tulos
- Diretrizes de formataÃ§Ã£o para rich text
- Exemplos de estrutura de conteÃºdo
- Procedimentos de teste

**Status Atual**: Todos os 15 capÃ­tulos possuem conteÃºdo completo extraÃ­do dos arquivos DOCX originais.

## InstalaÃ§Ã£o e ConfiguraÃ§Ã£o

```bash
# Clone o repositÃ³rio
git clone [repository-url]

# Instale as dependÃªncias
cd webapp
npm install

# FaÃ§a o build da aplicaÃ§Ã£o
npm run build

# Inicie a aplicaÃ§Ã£o
npm run serve

# Ou use PM2
pm2 start ecosystem.config.cjs
```

### Notas de ConfiguraÃ§Ã£o
- O `vite.config.js` inclui configuraÃ§Ã£o `preview.allowedHosts` para deployment em sandbox
- Atualize o array de hosts permitidos se fizer deploy em domÃ­nios diferentes
- ConfiguraÃ§Ã£o atual suporta: `3000-ipxioi0x16zdyte00malr-d0b9e1e2.sandbox.novita.ai`

## VariÃ¡veis de Ambiente
Atualmente nenhuma variÃ¡vel de ambiente Ã© necessÃ¡ria. VersÃµes futuras podem precisar:
- `VITE_API_URL` - Endpoint da API backend
- `VITE_AUTH_TOKEN` - Token de autenticaÃ§Ã£o
- `VITE_ANALYTICS_ID` - ID de rastreamento de analytics

## Contribuindo
Esta Ã© uma plataforma educacional projetada para ajudar consultores a dominar habilidades de consultoria de IA. ContribuiÃ§Ãµes para melhorias de conteÃºdo e aprimoramento de recursos sÃ£o bem-vindas.

## LicenÃ§a
ProprietÃ¡rio - Todos os direitos reservados

---

**ConstruÃ­do com â¤ï¸ para Consultores de IA**

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe