# Conexão
## Senhas do servidor:
- ...

## Conectar SSH:
- user:	ubuntu
- host:	54.171.101.244
- port:	22
- key:	pageguild_key.pem

## Conectar à BD:
- HOST: 54.171.101.244
- PORT: 5432
- DB_NAME: pageguild
- USER_NAME: pageguild_adm
- USER_PASS: p4g3gu1ld

# Configuração
## Configurar a base de dados no servidor para aceitar ligações externas, feitas pelo ssh:

- Encontrar o arquivo de configuração do postgres. No nosso caso, como usamos ubuntu, estava em /etc/postgresql/12/main/.
  ```
     sudo find / -name "postgresql.conf" 
  ```
- Alterar no arquivo postgresql.conf: Descomentar a linha que diz # listen_addresses = ‘localhost’ e trocar ‘localhost’ por ‘*’.
  ```
     # listen_addresses = ‘localhost’
  ```
  &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr; &darr;
  ```
     listen_addresses = ‘*’
  ```
- Alterar no arquivo pg_hba.conf: adicionar ao fim do ficheiro:
  ```
     host	all	 all	 0.0.0.0/0	 md5
     host	all	 all	 ::/0		 md5
  ```
- Reinciar o postgres:
  ```bash
   sudo service postgresql restart
  ```

## Configurar o AWS para conexões na porta 5432 (***Porta padrão do PostgreSQL***)
- No site da [AWS](https://eu-west-1.console.aws.amazon.com/ec2/v2/home?region=eu-west-1#Instances), encontrar a instância da máquina, a EC2 e descobrir seu **security group**
- No canto esquerdo da página, irá:
  - Encontrar na sidebar uma seção de **Network & Security**
  - Clicar no botão de **Security Groups**
- Selecione o security group associado à instância e vá a **Inbound Rules** no canto inferior da página
- Clique para editar as inbound rules e adicione uma nova, com o **Type** de ***PostgreSQL***
  - Pode deixar o **Source** em **Custom** e o ip em **0.0.0.0/0**, para aceitar qualquer conexão (***Desde que tenha as credenciais do Postgres***)
    ou especificar os ip's permitidos