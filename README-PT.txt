ALAMEDA 04 — SITE INICIAL

Conteúdo:
- index.html: site público.
- content/imoveis/apulia-t3.json: primeiro imóvel (dados iniciais a confirmar).
- .pages.yml: configuração do Pages CMS para criar/editar/apagar imóveis.
- public/uploads: pasta para fotografias.

IMPORTANTE:
1. O endereço de email do formulário é provisório: contacto@alameda04.pt. Substituir pelo email real.
2. A fotografia da ficha do imóvel é ilustrativa; substituir por fotografias próprias/autorizadas.
3. Confirmar a área do imóvel: o anúncio tem referências diferentes à área (139 m² na ficha e 123 m² na descrição).
4. Antes de publicar mediação para terceiros, aguardar licença AMI. O texto atual limita-se à apresentação de imóveis próprios.
5. O site ainda não está publicado. O CMS requer um repositório GitHub e configuração da conta Pages CMS.

GESTÃO DE IMÓVEIS:
- Criar um repositório privado no GitHub e carregar todos os ficheiros.
- Publicar o repositório em Cloudflare Pages usando integração Git.
- Abrir https://app.pagescms.org, entrar com GitHub, escolher o repositório.
- O ficheiro .pages.yml define a coleção “Imóveis”.
- Ao guardar alterações no Pages CMS, os ficheiros JSON são atualizados no GitHub e o Cloudflare Pages volta a publicar o site.

Alojamento Cloudflare Pages Free e Pages CMS Hosted Free têm planos gratuitos; domínio próprio é pago.
