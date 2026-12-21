<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Enviando e-mail usando OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Desde a versão 6.2, o Joomla oferece suporte à autenticação OAuth 2.0 para conexões SMTP.

Em vez de armazenar a senha da conta SMTP, o Joomla autoriza o acesso por meio do provedor de e-mail. O provedor retorna um **token de atualização** (*refresh token*) de longa duração, que o Joomla pode usar posteriormente para solicitar **tokens de acesso** (*access tokens*) de curta duração para a autenticação SMTP.

O fluxo básico é:

    Joomla
      ↓
    Página de autorização do provedor OAuth
      ↓
    O usuário inicia sessão e concede acesso
      ↓
    O provedor redireciona de volta para o Joomla
      ↓
    O Joomla recebe um código de autorização
      ↓
    O Joomla troca o código por tokens
      ↓
    O token de atualização é armazenado
      ↓
    Os tokens de acesso são criados quando a autenticação SMTP é necessária

A senha SMTP, portanto, não é usada para a autenticação OAuth 2.0.

## Antes de começar

A configuração consiste em várias etapas.

1.  Crie ou registre uma aplicação OAuth com seu provedor de e-mail.
2.  Configure o URI de redirecionamento permitido da aplicação.
3.  Configure as permissões SMTP ou os escopos OAuth necessários.
4.  Crie um ID do cliente e um segredo do cliente.
5.  Se exigido pelo provedor, publique, implante ou ative a aplicação OAuth.
6.  Aguarde até que as alterações no lado do provedor tenham sido propagadas. Dependendo do provedor e da configuração do tenant, isso pode levar aproximadamente até uma hora.
7.  Insira as configurações do OAuth no Joomla.
8.  Salve a configuração do Joomla.
9.  Inicie a autorização OAuth pelo Joomla.
10.  Inicie sessão na conta SMTP e conceda a permissão solicitada.
11.  Verifique se o Joomla recebeu e armazenou um token de atualização.
12.  Envie um e-mail de teste.

Não presuma que uma aplicação OAuth recém-criada ou modificada possa ser usada imediatamente. As alterações de configuração no lado do provedor podem levar algum tempo para entrar em vigor.

## Configurações do OAuth 2.0 do Joomla

Abra:

    Sistema
    → Configuração global
    → Servidor
    → E-mail

Selecione:

    Mailer: SMTP
    Autenticação SMTP: OAuth 2.0

O Joomla exibirá então os campos de configuração do OAuth 2.0.

### Endereço de e-mail do remetente

O **Endereço de e-mail do remetente** configurado deve corresponder à caixa de correio usada como nome de usuário SMTP.

Exemplo:

    Endereço de e-mail do remetente:
    user@example.com
    
    Nome de usuário SMTP:
    user@example.com

Na configuração padrão do SMTP com OAuth 2.0, ambos os valores devem se referir à mesma caixa de correio.

Usar um endereço de remetente diferente pode exigir permissões adicionais no lado do provedor, como **Enviar como**, aliases ou permissões de caixa de correio delegadas, e, caso contrário, pode fazer com que o provedor rejeite a mensagem.

### Nome de usuário SMTP

O nome de usuário SMTP identifica a caixa de correio que o Joomla usa para a autenticação SMTP.

Normalmente, trata-se do endereço de e-mail completo:

    user@example.com

A conta autorizada durante o fluxo OAuth normalmente deve ser a mesma conta.

### ID do cliente OAuth2

O ID do cliente identifica a aplicação OAuth registrada com o provedor de e-mail.

Ele é gerado pelo provedor quando a aplicação OAuth ou o cliente OAuth é criado.

Exemplo:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

O ID do cliente não é um segredo.

### Segredo do cliente OAuth2

O segredo do cliente autentica a aplicação OAuth do Joomla junto ao provedor.

Ele é criado pelo provedor junto com a aplicação OAuth ou após sua criação.

Exemplo:

    Segredo do cliente OAuth2:
    ••••••••••••••••

O segredo do cliente deve ser mantido em sigilo.

Ele não deve ser:

*   publicado
*   submetido a um repositório público
*   incluído na documentação
*   compartilhado entre instalações do Joomla não relacionadas, a menos que se pretenda usar a mesma aplicação OAuth

### Escopo OAuth2

O escopo informa ao provedor quais permissões o Joomla solicita.

Os escopos são específicos de cada provedor.

Para a autenticação SMTP, o escopo normalmente concede permissão para acessar ou enviar e-mails pela caixa de correio do usuário.

Um ou mais escopos podem ser solicitados.

Se vários escopos forem necessários, normalmente eles são separados por espaços:

    scope1 scope2 scope3

O valor exato do escopo depende do provedor de e-mail.

### URL de autorização OAuth2

A URL de autorização é o endpoint do provedor no qual o usuário inicia sessão e concede acesso ao Joomla.

O Joomla redireciona o administrador para essa URL quando a autorização OAuth é iniciada.

O provedor então:

1.  autentica o usuário
2.  exibe as permissões solicitadas
3.  solicita o consentimento, se necessário
4.  redireciona o navegador de volta para o Joomla

A URL exata depende do provedor.

### URL do token OAuth2

A URL do token é o endpoint do provedor que o Joomla usa para trocar as credenciais OAuth.

Ela é usada para duas operações importantes.

Primeiro, após a autorização:

    código de autorização
        ↓
    endpoint de token
        ↓
    token de acesso + token de atualização

Posteriormente:

    token de atualização
        ↓
    endpoint de token
        ↓
    novo token de acesso

Normalmente, o administrador nunca interage diretamente com esse endpoint.

## URI de redirecionamento do OAuth

Os provedores OAuth exigem que a URL de callback do Joomla seja registrada no aplicativo OAuth.

Para o Joomla, a URL de callback é:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Substitua:

    https://www.example.com

pela URL real do site Joomla.

A URI de redirecionamento configurada no provedor deve corresponder à URI que o Joomla envia durante a autorização.

Em particular, verifique:

*   protocolo
*   nome do host
*   caminho
*   string de consulta
*   caminho do administrador do Joomla

Por exemplo:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

e:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

são URIs de redirecionamento diferentes.

## Resumo do Microsoft 365

Para uma configuração típica do Microsoft 365 com um único locatário, use:

    Host SMTP:
    smtp.office365.com
    
    Porta SMTP:
    587
    
    Segurança SMTP:
    STARTTLS
    
    Autenticação SMTP:
    OAuth 2.0
    
    Endereço de e-mail do remetente:
    user@example.com
    
    Nome de usuário SMTP:
    user@example.com
    
    ID do cliente OAuth2:
    <ID do aplicativo (cliente)>
    
    Segredo do cliente OAuth2:
    <Valor do segredo do cliente>
    
    Escopo OAuth2:
    https://outlook.office.com/SMTP.Send offline_access
    
    URL de autorização OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    URL do token OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Registre esta URI de redirecionamento no Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Além disso, certifique-se de que **SMTP autenticado** esteja habilitado para a caixa de correio.

Depois de alterar o aplicativo, as permissões ou as configurações do Exchange, aguarde aproximadamente uma hora para que as alterações sejam propagadas.

### Visão geral do Microsoft 365

A configuração da Microsoft consiste em:

1.  Registrar um aplicativo no Microsoft Entra.
2.  Configurar a URI de redirecionamento do Joomla.
3.  Configurar as permissões delegadas de SMTP.
4.  Criar um segredo do cliente.
5.  Certificar-se de que a autenticação SMTP esteja habilitada para a caixa de correio.
6.  Aguardar a propagação das alterações de configuração, se necessário.
7.  Inserir as configurações do aplicativo no Joomla.
8.  Autorizar a caixa de correio pelo Joomla.

As alterações nos registros de aplicativos, permissões, consentimento ou configurações do Exchange podem não entrar em vigor imediatamente. Em alguns ambientes, a propagação pode levar aproximadamente uma hora.

### 1. Registrar o aplicativo

Abra o centro de administração do Microsoft Entra.

Navegue até:

    Identidade
    → Aplicativos
    → Registros de aplicativos
    → Novo registro

Insira um nome como:

    Joomla SMTP OAuth

Para uma instalação do Joomla usada com uma única organização do Microsoft 365, normalmente é apropriado um registro de locatário único:

    Contas somente neste diretório organizacional

Após o registro, anote:

    ID do aplicativo (cliente)
    ID do diretório (locatário)

Ambos os valores estão disponíveis na página Visão geral do aplicativo.

### 2. Configurar a URI de redirecionamento

Abra:

    Registros de aplicativos
    → Joomla SMTP OAuth
    → Autenticação

Adicione uma plataforma:

    Web

Registre a URL de callback do Joomla:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Use a URL real do site Joomla.

### 3. Configurar as permissões SMTP

O Joomla requer acesso SMTP delegado.

A permissão SMTP é:

    https://outlook.office.com/SMTP.Send

O Joomla também requer um token de atualização para que a autenticação SMTP continue funcionando sem que o administrador precise entrar novamente.

Portanto, o escopo do Joomla deve incluir:

    offline_access

O escopo final é:

    https://outlook.office.com/SMTP.Send offline_access

Dependendo das políticas do Microsoft Entra da organização, pode ser necessário o consentimento do administrador.

### 4. Criar o segredo do cliente

Navegue até:

    Registros de aplicativos
    → Joomla SMTP OAuth
    → Certificados e segredos
    → Segredos do cliente
    → Novo segredo do cliente

Crie um segredo.

A Microsoft exibe valores como:

    ID do segredo
    Valor

O Joomla requer o:

    Valor

real.

Não insira o ID do segredo.

Armazene o segredo imediatamente, pois a Microsoft pode exibir o valor apenas uma vez.

### 5. Habilitar a autenticação SMTP

A autorização OAuth, por si só, não é suficiente se a autenticação SMTP estiver desabilitada para a caixa de correio.

No centro de administração do Microsoft 365, verifique o usuário afetado.

Navegue aproximadamente até:

    Usuários
    → Usuários ativos
    → Usuário
    → E-mail
    → Gerenciar aplicativos de e-mail

Certifique-se de que:

    SMTP autenticado

esteja habilitado.

As políticas do Exchange Online em toda a organização ou as configurações de segurança da Microsoft também podem desabilitar a autenticação SMTP.

Se o fluxo OAuth for bem-sucedido, mas o SMTP ainda falhar, esta configuração deve ser uma das primeiras coisas a verificar.

As alterações nas configurações do Exchange ou da caixa de correio podem levar algum tempo para serem propagadas.

### 6. Configurar o Joomla

Use:

    Host SMTP:
    smtp.office365.com
    
    Porta SMTP:
    587
    
    Segurança SMTP:
    STARTTLS
    
    Autenticação SMTP:
    OAuth 2.0
    
    Endereço de e-mail do remetente:
    user@example.com
    
    Nome de usuário SMTP:
    user@example.com

O **Endereço de e-mail do remetente** e o **Nome de usuário SMTP** normalmente devem ser idênticos.

Usar um endereço de remetente diferente pode exigir permissões adicionais do Microsoft 365, como **Enviar como**.

#### ID do cliente OAuth2 do Microsoft 365

Use o:

    ID do aplicativo (cliente)

do aplicativo do Entra.

#### Segredo do cliente OAuth2 do Microsoft 365

Use o **Valor** do segredo do cliente.

#### Escopo OAuth2 do Microsoft 365

https://outlook.office.com/SMTP.Send offline_access

#### URL de autorização OAuth2 do Microsoft 365

Para um aplicativo de locatário único:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Substitua `TENANT_ID` pelo ID do diretório (locatário).

#### URL do token OAuth2 do Microsoft 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Use o mesmo ID do locatário.

### 7. Autorizar a conta

Salve a configuração do Joomla.

Inicie a autorização OAuth.

O Joomla redireciona o navegador para a Microsoft.

Entre usando a conta configurada como:

    Nome de usuário SMTP

Aprove as permissões solicitadas.

A Microsoft redireciona o navegador de volta para o Joomla.

O Joomla então troca o código de autorização por tokens OAuth e armazena o token de atualização.

Depois disso, o Joomla poderá obter novos tokens de acesso sem exigir um login interativo.

## Resumo do Google Gmail e Google Workspace

Para Gmail ou Google Workspace, use:

    Host SMTP:
    smtp.gmail.com
    
    Porta SMTP:
    587
    
    Segurança SMTP:
    STARTTLS
    
    Autenticação SMTP:
    OAuth 2.0
    
    Endereço de e-mail do remetente:
    user@example.com
    
    Nome de usuário SMTP:
    user@example.com
    
    ID do cliente OAuth2:
    <Google OAuth Client ID>
    
    Segredo do cliente OAuth2:
    <Google OAuth Client Secret>
    
    Escopo OAuth2:
    https://mail.google.com/
    
    URL de autorização OAuth2:
    https://accounts.google.com/o/oauth2/v2/auth
    
    URL do token OAuth2:
    https://oauth2.googleapis.com/token

Registre este URI de redirecionamento para o cliente OAuth do Google:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

O cliente OAuth deve usar o tipo de aplicativo:

    Aplicativo Web

Dependendo do público, do status de publicação, da configuração de usuários de teste e dos escopos solicitados, talvez seja necessário publicar o aplicativo OAuth ou disponibilizá-lo de outra forma para o usuário SMTP.

Depois de alterar a configuração do aplicativo OAuth, aguarde aproximadamente uma hora para que as alterações sejam propagadas.

### Visão geral do Google

A configuração do Google consiste em:

1.  Criar ou selecionar um projeto do Google Cloud.
2.  Configurar o Google Auth Platform / consentimento do OAuth.
3.  Configurar o escopo necessário do Gmail.
4.  Criar um cliente OAuth Web.
5.  Configurar o URI de redirecionamento do Joomla.
6.  Publicar ou disponibilizar o aplicativo OAuth para os usuários pretendidos.
7.  Aguardar a propagação das alterações de configuração, se necessário.
8.  Inserir as informações do cliente OAuth no Joomla.
9.  Autorizar a conta do Gmail ou do Google Workspace.

As alterações na configuração do OAuth do Google, na configuração de consentimento, nos escopos, na configuração de usuários de teste ou na publicação do aplicativo podem não entrar em vigor imediatamente. Em alguns casos, aguarde aproximadamente uma hora antes de considerar uma configuração como corrompida.

### 1. Criar ou selecionar um projeto do Google Cloud

Abra o Google Cloud Console.

Crie um novo projeto ou selecione um projeto existente destinado à instalação do Joomla.

A configuração e as credenciais do OAuth pertencem a este projeto.

### 2. Configurar o Google Auth Platform

Abra:

    Google Auth Platform

Configure os seguintes itens do aplicativo:

    Branding
    Público
    Acesso a dados

No mínimo, configure:

*   nome do aplicativo
*   e-mail de suporte
*   contato do desenvolvedor
*   público-alvo

Para uma organização do Google Workspace, um aplicativo destinado apenas a usuários dentro da organização normalmente pode usar um público interno.

Para aplicativos externos, configure o status de publicação e os usuários de teste apropriados.

### 3. Configurar o escopo do Gmail

Para o acesso OAuth SMTP do Gmail, use:

    https://mail.google.com/

Isso concede o acesso OAuth necessário para a autenticação SMTP do Gmail.

O escopo é considerado confidencial ou restrito pelo Google, portanto, requisitos adicionais de verificação do Google podem ser aplicados a aplicativos públicos.

Para uso organizacional privado, especialmente com o Google Workspace, os requisitos podem ser diferentes.

### 4. Criar o cliente OAuth

Abra:

    Google Auth Platform
    → Clientes

Crie um novo cliente OAuth.

Escolha:

    Aplicativo Web

O Joomla é um aplicativo Web do lado do servidor e requer um cliente OAuth Web.

### 5. Configure o URI de redirecionamento

No cliente OAuth, adicione o URI de redirecionamento autorizado:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Use o URL exato do Joomla.

O URL completo de callback deve ser registrado.

Registrar apenas:

    https://www.example.com

não é suficiente.

### 6. Publique ou ative o aplicativo

Dependendo do público configurado e do tipo de conta do Google, pode ser necessário publicar o aplicativo ou adicionar usuários explicitamente como usuários de teste.

Antes de solucionar problemas no Joomla, verifique se a conta usada para SMTP tem permissão para autorizar o aplicativo OAuth.

Após alterar:

*   público
*   usuários de teste
*   escopos solicitados
*   status de publicação
*   configuração do cliente OAuth

aguarde algum tempo para que as alterações sejam propagadas.

Em alguns casos, isso pode levar aproximadamente uma hora.

### 7. Copie as credenciais OAuth

O Google fornece:

    Client ID
    Client Secret

Um ID do cliente do Google normalmente se parece com:

    123456789012-example.apps.googleusercontent.com

Copie ambos os valores para o Joomla.

Mantenha o segredo do cliente privado.

### 8. Configure o Joomla

Use:

    SMTP Host:
    smtp.gmail.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com

O **From Email Address** e o **SMTP Username** normalmente devem ser idênticos.

Usar um endereço de remetente diferente pode exigir configuração adicional de alias ou delegação no Google Workspace ou no Gmail.

#### ID do cliente OAuth2 do Google

Use o ID do cliente OAuth criado no Google Cloud.

#### Segredo do cliente OAuth2 do Google

Use o segredo criado para o cliente OAuth do Google.

#### Escopo OAuth2 do Google

https://mail.google.com/

#### URL de autorização OAuth2 do Google

https://accounts.google.com/o/oauth2/v2/auth

#### URL do token OAuth2 do Google

https://oauth2.googleapis.com/token

### 9. Autorize a conta

Salve a configuração do Joomla.

Inicie a autorização OAuth.

O Joomla redirecionará o administrador para o Google.

Faça login usando a conta do Gmail ou do Google Workspace configurada como:

    SMTP Username

Aprove a permissão do Gmail solicitada.

O Google redirecionará de volta para o Joomla.

O Joomla trocará o código de autorização por tokens OAuth e armazenará o token de atualização.

O token de atualização será usado para solicitar novos tokens de acesso de curta duração sempre que a autenticação SMTP for necessária.

## Verificação final

Após concluir a configuração, verifique o seguinte:

*   A autenticação SMTP está definida como `OAuth 2.0`.
*   From Email Address corresponde ao nome de usuário SMTP.
*   O nome de usuário SMTP corresponde à caixa de correio autorizada.
*   O ID do cliente está correto.
*   O segredo do cliente está correto.
*   O escopo corresponde ao provedor.
*   O URL de autorização está correto.
*   O URL do token está correto.
*   O URL de callback do Joomla está registrado exatamente no provedor.
*   O aplicativo OAuth está ativado ou publicado para o usuário afetado.
*   As alterações no lado do provedor tiveram tempo suficiente para serem propagadas.
*   O Joomla concluiu a autorização OAuth com sucesso.
*   O Joomla recebeu um token de atualização.
*   Um e-mail de teste do Joomla pode ser enviado com sucesso.

*Traduzido por openai.com*