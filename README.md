# Projeto Terraform AWS EC2 com CI/CD

Este projeto usa Terraform para criar e gerenciar uma instância EC2 e uma VPC na AWS. Ele também configura um pipeline CI/CD utilizando GitHub Actions para validação e implantação automática.

## Estrutura do Projeto

- `main.tf`: Arquivo principal do Terraform que define a VPC, Subnet e a instância EC2.
- `variables.tf`: Arquivo de variáveis que define as variáveis usadas no projeto.
- `outputs.tf`: Arquivo de saídas que exibe informações sobre os recursos criados.
- `.github/workflows/ci.yml`: Workflow de integração contínua para validação e plano do Terraform.
- `.github/workflows/cd.yml`: Workflow de entrega contínua para aplicar a configuração do Terraform e criar os recursos na AWS.

## Validação e deploy seguro

O CI executa `terraform init -backend=false` e `terraform validate` sem credenciais AWS. O Trivy verifica a configuração de infraestrutura. Nenhum push deve aplicar recursos automaticamente.

O workflow CD é manual e começa com `apply=false`. Configure previamente o ambiente GitHub `aws-lab`, os revisores/proteções disponíveis, a role AWS OIDC restrita ao repositório e ambiente, e as variáveis `AWS_ROLE_ARN` e `TF_STATE_BUCKET`. O bucket S3 deve existir, ter criptografia, versionamento, bloqueio de acesso público e permissões mínimas de estado/lock.

**Atenção:** se este laboratório já gerencia recursos, localize e preserve o estado anterior, migre-o ou importe os recursos de forma controlada antes de executar qualquer plan/apply. Não use um estado vazio para recriar infraestrutura existente. Verifique os custos e o plano. Somente solicite apply após revisão e autorização. O uso de `apply=true` gera e aplica o plano daquela execução, não reutiliza um plano de outra execução.

As chaves AWS de longa duração não são necessárias neste fluxo. Não remova credenciais anteriores sem verificar os consumidores e revogá-las no IAM de forma coordenada.

## Outputs

Após a execução do Terraform, as seguintes saídas são geradas:

- **vpc_id**: O ID da VPC criada.
- **subnet_id**: O ID da Subnet criada.
- **instance_id**: O ID da instância EC2 criada.
- **public_ip**: O endereço IP público da instância EC2.

## Limpeza

Revise um plano de destruição usando o estado correto e confirme os custos e recursos antes de remover qualquer infraestrutura.

## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).