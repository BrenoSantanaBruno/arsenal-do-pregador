# Arsenal do Pregador — subir no ar

Pasta pronta. Sobe inteira, mantendo a estrutura.

```
index.html              landing de vendas
video/vsl-arsenal.mp4   VSL de 124s
video/poster-vsl.jpg    capa do vídeo
app/index.html          o produto (a ferramenta)
```

Hospedagem estática serve: Vercel, Netlify, Cloudflare Pages, S3. Nada de build,
nada de servidor. Arrastar a pasta resolve.

Depois de publicar, você terá dois endereços:

- `https://SEUDOMINIO.com.br/` → landing
- `https://SEUDOMINIO.com.br/app/` → **a ferramenta (é isto que o comprador acessa)**

---

## 1. Kiwify — criar o produto

Produto de **pagamento único**, não assinatura.

| Campo | Valor |
|---|---|
| Nome | Arsenal do Pregador |
| Preço | R$ 27,60 |
| Parcelamento | 12x (fica R$ 2,30 — é o número da landing) |
| Tipo | Curso / área de membros |
| Garantia | 7 dias |

## 2. Kiwify — entregar a ferramenta

⚠️ **Não suba o `app/index.html` como arquivo dentro da Kiwify.** A área de membros
renderiza conteúdo embutido em iframe de origem opaca, e nesse modo o navegador bloqueia
o armazenamento local — "Meus Esboços" e o Planner param de salvar. É justamente o
recurso que segura o cliente nos 7 dias de garantia.

Faça assim: hospede o `app/` no seu domínio e, dentro da Kiwify, crie uma aula cujo
conteúdo é **o link** `https://SEUDOMINIO.com.br/app/` com um botão "Abrir o Arsenal".

Teste depois de publicar: abrir, salvar um esboço, **fechar a aba, reabrir**. Se o esboço
continuar em "Meus", está certo.

## 3. Landing — os quatro valores

No fim do `index.html`, bloco `CONFIG`:

| Valor | Onde consegue |
|---|---|
| `CHECKOUT_URL` | Kiwify > Produto > Checkout > Link de checkout |
| `DEADLINE` | data real do fim do lote, horário de Brasília |
| `VAGAS` | quantas restam no lote |
| `PIXEL_META` | ID do pixel, ou `""` para não carregar |

O contador conta para prazo fixo — não reseta por visita. Quando zera, zera para todos.
Se o lote acabar e você esquecer de atualizar, a página mostra 00:00:00 e continua vendendo.

## 4. O que ainda falta

**Depoimentos.** A seção está comentada no HTML. Quando tiver print real de aluno real,
descomente e troque as `div.slot-card` por `<img src="video/depoimento-1.jpg">`.
Não publicar com prova inventada — chargeback e denúncia de anúncio vêm daí.

**CNPJ.** O rodapé traz só a marca e o suporte. Quando o cliente passar o CNPJ real,
entra na mesma linha.

---

## Escada de oferta

| Etapa | Produto | Preço |
|---|---|---|
| Front | Arsenal do Pregador | R$ 27,60 |
| Order bump | Pacote ampliado de ocasiões | R$ 19,90 |
| Upsell 1 | Formação Teológica + 5 certificados de curso livre | R$ 97 |
| Upsell 2 | Novos esboços todo mês | R$ 27/mês |

Certificado é **de curso livre**. Nunca "reconhecido pelo MEC" — a landing já tem o
disclaimer no rodapé e recusa esse público na seção "não é pra você".
