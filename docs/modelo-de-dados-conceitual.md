# Modelo de dados conceitual — ObrasUrbanismo-IA

**Status:** documentação inicial — sem código, sem implantação, sem alegação de validação com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- requerimentos e análise documental;
- alvarás e autorizações parametrizados;
- cadastro de projetos e responsáveis técnicos;
- vistorias e notificações;
- consulta de situação do pedido;
- mapa de processos e áreas, quando houver base geográfica válida;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Referências a outros sistemas por identificador e API, sem duplicar cadastros mestres.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
