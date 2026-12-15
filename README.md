# Viver Bem com EM — piloto com conta

[Abrir no telefone](https://saviocipriano12.github.io/viver-bem-com-em-teste/)

Abra no Safari do iPhone ou no Chrome do Android. Versão piloto-conta-2026-12-15, origem 14ff202fdbc8bd0cdc2aaf1f5b6944006d767286. Este repositório público contém somente os arquivos compilados; o código-fonte permanece privado.

Crie sua conta com o e-mail autorizado da equipe do Supabase, confirme o link do e-mail e entre. O provedor padrão limita o envio a endereços da equipe do projeto; outros destinatários dependem de SMTP próprio. Nenhum serviço pago foi contratado. Confirmação e recuperação aceitam os links padrão.

Diário, agenda, exames manuais, memórias, preferências e dúvidas são salvos no Supabase da conta. Espere **Dados salvos no servidor** antes de sair. A sessão fica em memória: ao recarregar ou expirar, entre novamente; os registros confirmados continuam no backend. Os dados da antiga prévia local não são enviados automaticamente.

Não há edição offline ou combinação automática de alterações simultâneas. Se outra sessão alterar a conta, preserve uma exportação antes de sair e abrir novamente. A exportação JSON ainda não tem restauração automática. Apagar os registros nos ajustes afeta os registros ativos em todos os aparelhos, mantendo a conta de acesso. Arquivos exportados e backups do provedor têm retenção separada.

**Conversa paga com IA desativada por escolha do responsável.** A função hospedada está bloqueada e sua quota começa zerada/desativada; nenhum áudio ou texto do piloto é enviado à OpenAI. A voz de apresentação é do aparelho.

Validação: 263 testes, tipos, lint, exportação web, QA Auth/REST local e hospedada com duas contas fictícias, isolamento, conflito, confirmação/recuperação e nova sessão. Na interface em tela 390 × 844, um registro voltou do backend após recarregar e entrar; PDF de uma página gerado. Sem validação em Android/iPhone físicos, execução nativa ou uso clínico. A entrega de e-mail na caixa de entrada do responsável ainda deve ser conferida.

Avisos conhecidos do Supabase: proteção contra senhas vazadas desativada no Auth e RLS sem políticas para usuários na quota privada, de acesso exclusivo do serviço. O piloto não é uma liberação geral para uso clínico. Não envie dados pessoais em commits, issues ou arquivos do GitHub. Os registros digitados vão ao Supabase, não ao repositório; o GitHub recebe as requisições normais de acesso ao site.
