# Projeto - Arquiteturas AWS

##  Sobre o Projeto

Este projeto apresenta duas arquiteturas para processamento de arquivos
na AWS.

-   **Arquitetura 1:** solução baseada em **Amazon EC2**, **Amazon EBS**
    e **Amazon RDS**.
-   **Arquitetura 2:** solução **Serverless** utilizando **Amazon S3**,
    **AWS Lambda** e **Amazon DynamoDB**.

## Diagrama 1 -- Arquitetura com EC2, EBS e RDS

![Diagrama 1](Diagrama.png)

### Fluxo

1.  O usuário envia um arquivo.
2.  O arquivo é armazenado no volume **D - EBS**.
3.  A instância **EC2** processa os dados.
4.  A EC2 utiliza o **Amazon RDS** para persistência.
5.  Um segundo volume **E - EBS** pode ser utilizado para armazenamento
    adicional.

### Funcionamento

1.  O usuário envia um arquivo.
2.  O arquivo é armazenado no volume **Amazon EBS (D:)**.
3.  A instância **Amazon EC2** realiza o processamento.
4.  Durante o processamento são realizadas consultas e gravações no
    **Amazon RDS**.
5.  O resultado pode ser salvo em outro volume **Amazon EBS (E:)**.
------------------------------------------------------------------------

## Diagrama 2 -- Processamento de Arquivos

![Diagrama 2](74ff0303-a4e3-4e31-a116-bba75069d3a2.png)

### Fluxo

1.  Um arquivo é enviado via **AWS CLI** para um bucket **Amazon S3**.
2.  O upload aciona uma **AWS Lambda** (Node.js, .NET Core ou Python).
3.  A função processa o conteúdo.
4.  Os dados são gravados no **Amazon DynamoDB**.
5.  O sistema de arquivos fornece os arquivos utilizados no processo.

### Funcionamento

1.  Um arquivo é enviado ao bucket **Amazon S3** utilizando a **AWS
    CLI**.
2.  O upload gera um evento.
3.  O evento aciona uma **AWS Lambda**.
4.  A Lambda processa os dados do arquivo.
5.  As informações são armazenadas no **Amazon DynamoDB**.


#  Tecnologias

  Serviço           Finalidade
  ----------------- ---------------------------
  Amazon EC2        Processamento
  Amazon EBS        Armazenamento persistente
  Amazon RDS        Banco de dados relacional
  Amazon S3         Armazenamento de objetos
  AWS Lambda        Processamento Serverless
  Amazon DynamoDB   Banco NoSQL
  AWS CLI           Envio de arquivos

------------------------------------------------------------------------

#  Benefícios

-   Alta disponibilidade
-   Escalabilidade automática
-   Processamento de arquivos
-   Persistência de dados
-   Arquitetura híbrida (EC2 + Serverless)
-   Fácil manutenção
-   Serviços totalmente gerenciados

##  Autor

Projeto desenvolvido para demonstração de arquiteturas AWS e
processamento de arquivos.
