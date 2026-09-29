# Implantação na AWS

O jogo é um site estático, publicado em **S3** (bucket privado) atrás de **CloudFront**
com Origin Access Control, via CloudFormation
([`deploy/aws/`](https://github.com/renatovicente/yom-kippur-game/tree/main/deploy/aws)).

## Pré-requisitos

- AWS CLI v2 autenticado (por exemplo, `aws sso login`).

## Publicar

```bash
cd deploy/aws
./deploy.sh                          # profile e região padrão do AWS CLI
AWS_PROFILE=meu-profile ./deploy.sh  # profile específico
./deploy.sh --stack outro-nome       # outro nome de stack
```

O script:

1. cria ou atualiza a stack `yom-kippur-game` a partir de `template.yaml`;
2. sincroniza `web/` para o bucket;
3. invalida o cache do CloudFront;
4. imprime a URL pública.

## Remover

Esvazie o bucket e apague a stack:

```bash
aws cloudformation delete-stack --stack-name yom-kippur-game
```

## Observações

- Os modelos MLP têm ~15 MB cada; o CloudFront os entrega com cache, mas o primeiro
  carregamento da IA Neural ou da IA Busca com MLP pode levar alguns segundos.
- Como a página é servida por HTTP(S), o `fetch` dos modelos funciona normalmente, ao
  contrário da abertura por `file://`.
