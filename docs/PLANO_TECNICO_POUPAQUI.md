# PoupAqui — plano técnico inicial

> Documento de trabalho. A implementação deve preservar o projeto existente e evitar substituir funcionalidades sem auditoria.

## 1. Objetivo

Evoluir o projeto CarrinhoEsperto para **PoupAqui**, uma plataforma de comparação de preços de supermercados, acessível pela Web e por aplicativo Android. **PoupIA** será o assistente inteligente dentro do produto.

Público: qualquer pessoa que queira comparar preços e economizar nas compras.

## 2. Estado atual identificado

Repositório: `Abraao-26/carrinho-esperto`  
Branch principal: `main`

Stack existente observada:
- Next.js 16 (App Router)
- React 19 e TypeScript
- Supabase JS
- Tailwind CSS 4
- Recharts
- PapaParse
- html5-qrcode

Já existem rotas e componentes relacionados a administração, busca, carrinho, conta, cadastro, empresa, login, favoritos, mercado, produto e scanner. Há também utilitários de favoritos, listas, localização, itens recentes e cliente Supabase.

**Decisão de segurança:** não apagar nem reescrever a aplicação existente antes de mapear suas telas, regras e integrações.

## 3. Direção de arquitetura

### Web
- Manter Next.js como aplicação Web inicial.
- Organizar componentes, serviços e regras de negócio para reduzir dependência direta das telas.
- Hospedar a aplicação em ambiente compatível com Next.js.

### Android
- Fazer uma avaliação técnica do projeto atual para escolher a estratégia de empacotamento Android.
- Avaliar primeiro uma camada Android com Capacitor, verificando rotas, autenticação, scanner, permissões e experiência em telas pequenas.
- Se a auditoria mostrar limitações importantes, criar cliente Android Expo/React Native compartilhando o mesmo backend e contratos de API.
- Não prometer APK/AAB pronto antes de compilar e testar em dispositivo/emulador.

### Backend e dados
- Manter Supabase como candidato principal, pois o repositório já usa `@supabase/supabase-js`.
- Usar PostgreSQL, Supabase Auth e Storage.
- Ativar Row Level Security (RLS) em todas as tabelas com dados de usuários.
- Nunca colocar chave `service_role`, segredos ou credenciais privadas no frontend.
- Segredos devem ficar em variáveis de ambiente do servidor.

## 4. Módulos do produto

1. **Conta:** cadastro, login, recuperação de acesso e perfil.
2. **Catálogo:** produtos, categorias, marcas, unidades e imagens.
3. **Mercados:** redes, lojas/unidades e localização.
4. **Preços:** preço atual, validade, origem, data de atualização e histórico.
5. **Comparação:** menor preço, comparação por loja e estimativa de economia.
6. **Listas e carrinho:** listas pessoais, itens, quantidades e compartilhamento.
7. **Favoritos e recentes:** produtos e mercados salvos.
8. **Scanner de comprovantes:** leitura de QR Code de NFC-e e importação validada dos itens.
9. **PoupIA:** busca em linguagem natural e explicação de comparações com base nos dados disponíveis.
10. **Administração:** gestão de mercados, produtos, preços, banners, importações e agendamentos.
11. **Premium:** plano previsto de R$ 9,99, com benefícios a definir e controle de assinatura.
12. **Pagamentos:** Pix e cartão por provedor especializado; não armazenar dados completos de cartão.

## 5. Modelo de dados preliminar

- `profiles`: perfil e preferências do usuário.
- `stores`: lojas/unidades e localização.
- `supermarkets`: redes/estabelecimentos.
- `categories`: categorias de produtos.
- `products`: catálogo de produtos, marca, unidade e código de barras.
- `store_prices`: preço observado por produto e loja, origem e validade.
- `price_history`: histórico de alterações de preço.
- `shopping_lists` e `shopping_list_items`: listas e itens.
- `favorites`: favoritos do usuário.
- `banners`: campanhas e ofertas exibidas.
- `receipts` e `receipt_items`: comprovantes e itens importados.
- `subscriptions` e `payments`: plano e situação de pagamento, sem dados sensíveis de cartão.
- `admin_audit_logs`: registro de ações administrativas.

O esquema definitivo será criado depois de revisar as telas e o banco Supabase atual, evitando duplicar tabelas existentes.

## 6. Regras importantes de qualidade

- Exibir data de atualização e origem dos preços.
- Não apresentar preço antigo como se fosse atual.
- Diferenciar preço confirmado, importado e informado pela comunidade.
- Validar unidade e quantidade antes de comparar produtos.
- Aplicar RLS e permissões por função (usuário, operador e administrador).
- Registrar alterações administrativas relevantes.
- Tratar erros de rede, estados vazios e carregamento.
- Testar acessibilidade, responsividade e desempenho.
- Proteger dados pessoais conforme a LGPD.

## 7. Fases de execução

### Fase 0 — auditoria
Mapear páginas, componentes, chamadas Supabase, tabelas, variáveis de ambiente e fluxos existentes. Identificar o que funciona, o que está incompleto e o que precisa de correção.

### Fase 1 — fundação
Definir identidade PoupAqui, padrões de interface, estrutura de serviços, permissões, ambiente de desenvolvimento e documentação.

### Fase 2 — experiência principal
Consolidar cadastro/login, busca, catálogo, mercados, comparação de preços, favoritos e listas.

### Fase 3 — dados e administração
Consolidar importação, atualização programada, histórico, validação de preços e painel administrativo.

### Fase 4 — recursos avançados
Scanner de NFC-e, PoupIA, compartilhamento, gráficos e banners.

### Fase 5 — monetização
Definir benefícios Premium, integrar provedor de pagamentos e implementar gestão de assinatura e cancelamento.

### Fase 6 — Android
Validar estratégia técnica, navegação, login, scanner, permissões, notificações se necessárias, compilação e testes em aparelhos.

### Fase 7 — publicação
Preparar produção Web, monitoramento, política de privacidade, termos, pacote Android e materiais da loja.

## 8. Critérios para considerar uma função pronta

Uma função só será marcada como concluída quando:
- estiver implementada;
- tiver estados de carregamento, sucesso e erro;
- respeitar autenticação e permissões;
- tiver sido testada no ambiente correspondente;
- não depender de dados fictícios sem identificação;
- estiver documentada quando exigir configuração externa.

## 9. Pendências que exigem acesso ou decisão do responsável

- Confirmar conexão ao projeto Supabase correto.
- Revisar variáveis de ambiente sem expor segredos.
- Escolher e conectar hospedagem de produção.
- Definir provedor de pagamentos e regras do Premium.
- Confirmar acesso de desenvolvedor Google Play quando chegar a publicação.

## 10. Próxima tarefa técnica

Executar a Fase 0: auditar todas as páginas e integrações existentes antes de alterar código. A primeira entrega será um inventário do que já existe, com riscos, lacunas e plano de correção priorizado.
