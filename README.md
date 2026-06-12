## Passo a Passo da Configuração (Azure SQL Database)

Abaixo está o fluxo detalhado para provisionar o banco de dados utilizando o Portal do Azure.

### Passo 1: Localizando o Serviço no Marketplace
Para provisionar o banco de dados, iniciaremos a busca no catálogo de serviços da Azure.

1. No portal do Azure, acesse a área de recursos e clique no botão **+ Create**.
2. Na barra de pesquisa do Marketplace, digite "database" para filtrar os serviços.
3. Localize o card **SQL Database** fornecido pela Microsoft.
4. Clique no botão **Create** e, no menu suspenso, selecione a opção **SQL Database**.

### Passo 2: Configurações Básicas (Aba Basics)
O processo de criação é dividido em abas de navegação. Iniciaremos pela aba principal:

1. Na aba **Basics**, vá até a seção **Project details**:
   * **Subscription:** Selecione a sua assinatura ativa (por exemplo, "Assinatura Pessoal").
   * **Resource group:** Clique no link **Create new**, localizado logo abaixo do campo, para criar um novo grupo de recursos que organizará e agrupará sua infraestrutura.
2. Na seção **Database details**:
   * **Database name:** Insira o nome identificador do seu banco de dados no campo de texto.
   * **Server:** Como estamos criando do zero, clique no link **Create new** logo abaixo da caixa de seleção para configurar o servidor lógico, definindo credenciais de administrador e a região de hospedagem.

### Passo 3: Configuração de Rede (Networking)
Esta é a etapa crítica para garantir que você consiga acessar o banco da sua máquina local de forma segura para desenvolvimento.

1. Após configurar a aba **Basics**, clique no botão **Next : Networking >** na parte inferior da tela.
2. Em *Connectivity method*, selecione **Public endpoint** .
3. Em *Firewall rules*, marque **Yes** para a opção "Allow Azure services and resources to access this server" (Permitir que os serviços e recursos do Azure acessem este servidor).
4. Marque **Yes** para "Add current client IPv4 address" (Adicionar o endereço IPv4 do cliente atual). Isso adiciona o seu IP atual à lista de permissões do firewall, permitindo o acesso via ferramentas de administração de banco de dados.

### Passo 4: Revisão e Implantação
1. Avance para a aba final **Review + create** (Revisar + criar).
2. Valide todas as configurações apresentadas no resumo e verifique o custo estimado.
3. Clique em **Create**. A implantação (deployment) da infraestrutura levará alguns minutos para ser concluída.

---

## 🔌 Conectando ao Banco de Dados

Após a conclusão da implantação, você precisará da string de conexão para plugar o banco à sua aplicação:

1. Clique em **Go to resource** na tela de sucesso da implantação.
2. No menu lateral esquerdo do recurso, sob a seção *Settings*, clique em **Connection strings**.
3. Copie a string de conexão no formato adequado (ADO.NET, JDBC, ODBC, etc.).
4. Utilize um cliente de banco de dados (como VS Code com extensão, DBeaver ou SQL Server Management Studio, entre outros) para testar a conexão utilizando o nome do servidor gerado (ex: `seuservidor.database.windows.net`), o login e a senha definidos durante o Passo 2.

---

## 💡 Resumos, Anotações e Boas Práticas

Para garantir uma infraestrutura resiliente e sustentável, considere as seguintes práticas de arquitetura de software e nuvem:

* **Camadas de Serviço (DTU vs vCore):** A Azure oferece modelos de cobrança baseados em DTU (unidades de transação) e vCore. Para aplicações que exigem alta escalabilidade e previsibilidade de hardware, o modelo vCore é superior. Para protótipos e construção de MVPs, as opções *Basic* ou *Serverless* ajudam a reduzir custos drasticamente.
* **Segurança e Isolamento:** Por padrão, o banco de dados nega acessos externos, alinhando-se a princípios de segurança rigorosos. Em ambientes de produção definitivos, evite expor o banco via IP público. Utilize configurações de **VNet (Virtual Networks)** e **Private Endpoints** para manter o tráfego isolado na rede interna da Azure.
* **Autenticação Centralizada:** Sempre que possível, substitua a autenticação tradicional de banco de dados (usuário/senha) pela integração com o **Microsoft Entra ID** (antigo Azure AD). Isso facilita o controle de permissões e evita a exposição de credenciais em repositórios de código limpo.
* **Observabilidade:** Configure o Azure Monitor para acompanhar a saúde da instância. Monitorar métricas de gargalo de CPU e falhas de conexão é fundamental para garantir a estabilidade da aplicação que consome estes dados.

---
*documento para fins de estudo e aplicação de infraestrutura em nuvem.*

