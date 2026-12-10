# Fretabus

Site institucional da **Fretabus**, associação sem fins lucrativos que oferece transporte fretado a
universitários residentes em Bertioga, com destino a Guarujá, Mogi das Cruzes e Santos. As rotas são noturnas,
exceto Santos, que também tem transporte no período matutino.

Site no ar: https://fretabus.netlify.app/

## Funcionalidades

### Implementado

- **Página inicial** (`Home.html`): apresentação da associação, missão, visão e valores, empresas parceiras
  (Mecânica Macaco Velho — revisão mensal da frota; Segurança+ — rastreamento das rotas) e formulário de
  contato (nome, e-mail e mensagem).
- **Cadastro de associados** (`Cadastro.html`): formulário com dados pessoais (nome completo, CPF, RG, data de
  nascimento), gênero, estado civil, curso, universidade e cidade (Guarujá, Mogi das Cruzes ou Santos),
  contato (e-mail, celular e fixo), endereço (CEP, rua, número, complemento e bairro), dados de acesso
  (nome de usuário e senha com confirmação), informações profissionais (ocupação e registro interno),
  documentos (foto 3x4, comprovante de residência, documento com foto e carteira de trabalho) e aceite dos
  termos de uso e da LGPD.
- **Área do associado** (`AreaAluno.html`): perfil, dados acadêmicos, serviços contratados (linha e validade),
  pagamentos (último pagamento e próximo vencimento) e notificações.
- **Política de privacidade** (`PoliticaPrivacidade.html`) e **Termos de uso** (`Termos.html`), atualizados
  em 27/07/2025.

> Os formulários (cadastro e contato) são apenas visuais — **não há back-end nem persistência de dados**,
> então nada enviado por eles é salvo. Os botões da área do associado (editar perfil, plano de descontos,
> renovação e baixar boleto) também não têm ação.

### Planejado

- Login e autenticação de associados
- Página de mecânicas parceiras com localização e contato
- Página de rotas e horários
- Persistência dos cadastros (back-end ou LocalStorage)
- Painel administrativo, pagamento/mensalidade e responsividade para celular
- Rastreamento de veículo em tempo real (opcional)

## Tecnologias utilizadas

- **HTML5**
- **CSS3** (um arquivo `.css` por página: `Home.css`, `Cadastro.css`, `AreaAluno.css`,
  `PoliticaPrivacidade.css`, `Termos.css`)

> Não há arquivos `.js` no projeto — o único JavaScript é inline, nos botões da página inicial.

## Estrutura do projeto

```text
Fretabus/
├── Home.html                  # página inicial (entrada do site — não há index.html)
├── Home.css
├── Cadastro.html              # formulário de cadastro de associados
├── Cadastro.css
├── AreaAluno.html             # área do associado
├── AreaAluno.css
├── PoliticaPrivacidade.html
├── PoliticaPrivacidade.css
├── Termos.html
├── Termos.css
└── README.md
```

## Pré-requisitos

- Navegador web atualizado
- (Opcional) Extensão Live Server no VS Code para desenvolvimento local

## Como executar

```bash
git clone https://github.com/beatrizjoliveira/Fretabus.git
cd Fretabus
```

Depois abra o arquivo `Home.html` no navegador (é a página inicial — **não existe `index.html`**), ou use o
Live Server no VS Code. Também é possível acessar o site publicado em https://fretabus.netlify.app/

## Autor

Desenvolvido por **Beatriz Oliveira** — [beatrizjoliveira](https://github.com/beatrizjoliveira)
