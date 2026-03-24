# App Paróquia Nossa Senhora da Conceição de Itapuã

Aplicativo completo para a Paróquia Nossa Senhora da Conceição de Itapuã, Salvador - BA. Desenvolvido com Next.js 15, Supabase e Tailwind CSS.

## Funcionalidades

### Para os Fiéis
- **Horários de Missas**: Visualize todos os horários de missas da semana
- **Agendamento de Confissões**: Agende seu horário para confissão diretamente pelo app
- **Eventos**: Fique por dentro de todos os eventos da paróquia
- **Avisos**: Receba os avisos importantes da comunidade
- **Liturgia do Dia**: Acesse as leituras e reflexões diárias
- **Blog**: Leia e interaja com os posts da comunidade (curtir e comentar)
- **Doação PIX**: Contribua facilmente com a paróquia via PIX

### Para Administradores (PASCOM)
- **Painel Administrativo Completo**: Gerencie todo o conteúdo do app
- **Sistema de Temas Litúrgicos**: Altere as cores do app conforme o tempo litúrgico
- **Gestão de Liturgias**: Publique as leituras e reflexões diárias com imagens
- **Gestão de Blog**: Crie e edite posts do blog
- **Gestão de Eventos**: Adicione e gerencie eventos
- **Gestão de Avisos**: Publique avisos para a comunidade
- **Gestão de Missas**: Configure os horários de missas
- **Gestão de Confissões**: Gerencie os horários disponíveis para confissão

---

## Como Usar o App

### Navegação Principal

O app possui uma navegação inferior com 5 abas principais:
1. **Início**: Página inicial com resumo de tudo
2. **Missas**: Horários de todas as missas
3. **Liturgia**: Liturgia do dia atual
4. **Blog**: Posts e reflexões da comunidade
5. **Perfil**: Sua conta e configurações

### Agendando uma Confissão

1. Na página inicial, clique em "Confissões" nos atalhos rápidos
2. Selecione a data desejada no calendário
3. Escolha um horário disponível
4. Confirme o agendamento (requer login)

### Fazendo uma Doação via PIX

1. Acesse "Doação PIX" pelos atalhos rápidos na página inicial
2. Escaneie o QR Code com seu app bancário
3. Ou copie a chave PIX manualmente

### Interagindo no Blog

1. Acesse a aba "Blog"
2. Clique em um post para ler o conteúdo completo
3. Faça login para curtir e comentar
4. Seus comentários aparecerão após moderação

---

## Guia do Administrador (PASCOM)

### Acessando o Painel Admin

1. Faça login com uma conta autorizada como PASCOM
2. No seu perfil, clique em "Painel Administrativo"
3. Você terá acesso a todas as ferramentas de gestão

### Alterando o Tema Litúrgico

O app suporta diferentes cores para cada tempo litúrgico:

| Tempo Litúrgico | Cor Principal | Quando Usar |
|-----------------|---------------|-------------|
| **Tempo Comum** | Verde | Maior parte do ano |
| **Advento** | Roxo | 4 semanas antes do Natal |
| **Natal** | Dourado | Natal até Batismo do Senhor |
| **Quaresma** | Roxo | Quarta-feira de Cinzas até Páscoa |
| **Páscoa** | Amarelo/Dourado | Páscoa até Pentecostes |
| **Festa** | Amarelo | Festas especiais |

**Para alterar:**
1. Acesse Admin > Tema da Igreja
2. Selecione o tempo litúrgico atual
3. Clique em "Salvar Alterações"
4. O app inteiro mudará para as novas cores

### Publicando a Liturgia do Dia

1. Acesse Admin > Liturgia do Dia
2. Clique em "Nova Liturgia"
3. Preencha os campos:
   - **Data**: Selecione a data
   - **Título**: Ex: "5º Domingo do Tempo Comum"
   - **1ª Leitura**: Cole o texto da primeira leitura
   - **Salmo**: Cole o salmo responsorial
   - **2ª Leitura**: Cole a segunda leitura (se houver)
   - **Evangelho**: Cole o texto do evangelho
   - **Reflexão**: Escreva uma reflexão para os fiéis
   - **Imagem**: Faça upload de uma imagem relacionada
4. Clique em "Publicar"

### Gerenciando Posts do Blog

1. Acesse Admin > Blog
2. Para criar um novo post:
   - Clique em "Novo Post"
   - Preencha título, conteúdo e imagem
   - Selecione se deseja publicar imediatamente
3. Para editar posts existentes:
   - Clique no ícone de edição ao lado do post
   - Faça as alterações necessárias
   - Salve as mudanças

### Configurando Horários de Missas

1. Acesse Admin > Missas
2. Adicione novos horários com:
   - Dia da semana
   - Horário
   - Local (Igreja Matriz, Capela, etc.)
   - Observações (se necessário)
3. Ative/desative horários conforme necessário

### Gerenciando Confissões

1. Acesse Admin > Confissões
2. Configure os horários disponíveis:
   - Data
   - Horário de início e fim
   - Padre responsável
   - Número de vagas
3. Visualize os agendamentos realizados
4. Cancele agendamentos se necessário

### Publicando Avisos

1. Acesse Admin > Avisos
2. Clique em "Novo Aviso"
3. Preencha:
   - Título do aviso
   - Conteúdo detalhado
   - Nível de prioridade (Normal, Importante, Urgente)
   - Data de expiração (opcional)
4. Publique o aviso

### Criando Eventos

1. Acesse Admin > Eventos
2. Clique em "Novo Evento"
3. Preencha todos os detalhes:
   - Nome do evento
   - Data e horário
   - Local
   - Descrição
   - Imagem do evento
4. Publique o evento

---

## Configuração Técnica

### Variáveis de Ambiente Necessárias

```env
NEXT_PUBLIC_SUPABASE_URL=sua_url_do_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_anonima
```

### Estrutura do Banco de Dados

O app utiliza as seguintes tabelas no Supabase:

- **profiles**: Dados dos usuários (nome, telefone, role)
- **church_settings**: Configurações da igreja (tema, PIX, etc.)
- **mass_schedules**: Horários de missas
- **events**: Eventos da paróquia
- **announcements**: Avisos
- **confession_slots**: Horários disponíveis para confissão
- **confession_bookings**: Agendamentos de confissão
- **liturgy**: Liturgias do dia
- **blog_posts**: Posts do blog
- **blog_comments**: Comentários nos posts
- **blog_likes**: Curtidas nos posts

### Roles de Usuário

- **user**: Fiel comum (pode agendar confissões, curtir e comentar)
- **pascom**: Administrador (acesso total ao painel admin)

### Tornando um Usuário Administrador

Para dar permissão de admin a um usuário, execute no SQL Editor do Supabase:

```sql
UPDATE profiles 
SET role = 'pascom' 
WHERE id = 'ID_DO_USUARIO';
```

---

## Temas Litúrgicos - Cores

### Verde (Tempo Comum)
- Principal: `#2E7D32`
- Secundário: `#4CAF50`
- Fundo: `#E8F5E9`

### Roxo (Advento/Quaresma)
- Principal: `#6A1B9A`
- Secundário: `#9C27B0`
- Fundo: `#F3E5F5`

### Dourado/Amarelo (Natal/Páscoa)
- Principal: `#F9A825`
- Secundário: `#FBC02D`
- Fundo: `#FFFDE7`

### Vermelho (Pentecostes/Mártires)
- Principal: `#C62828`
- Secundário: `#EF5350`
- Fundo: `#FFEBEE`

### Branco/Prata (Festas de Nossa Senhora)
- Principal: `#757575`
- Secundário: `#9E9E9E`
- Fundo: `#FAFAFA`

---

## Suporte

Para dúvidas ou problemas técnicos, entre em contato com a equipe de desenvolvimento ou a PASCOM da paróquia.

---

**Desenvolvido com amor para a comunidade de Nossa Senhora da Conceição de Itapuã**

*Salvador - Bahia - Brasil*
