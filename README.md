# laravel-repositories

Projeto de estudo em Laravel (2020) com um CRUD administrativo de produtos:
listagem paginada, busca por nome, criação/edição/exclusão com upload de
imagem e autenticação via `laravel/ui`.

> **Estado atual:** código de curso, parado desde novembro de 2020, sobre
> Laravel 7 (fora de suporte). Não é um projeto pronto para produção: há
> bugs conhecidos listados em [Problemas conhecidos](#problemas-conhecidos) e
> as dependências **não** foram atualizadas (ver
> [Dependências e atualização](#dependências-e-atualização)).

Apesar do nome do repositório, **não existe uma camada de Repository** no
código: não há classes `*Repository`, interfaces ou bindings. O
`ProductController` injeta o model `App\Models\Product` no construtor e o
guarda numa propriedade chamada `$repository`, chamando métodos do Eloquent
(`create`, `find`, `where`, `search`) diretamente nela.

## Estrutura do repositório

```text
.
├── README.md                  # este arquivo
├── .gitignore                 # .gitignore padrão do Laravel (na raiz)
├── laradock/                  # gitlink (mode 160000) SEM .gitmodules — ver abaixo
└── cursos/
    └── laravel-repositories/  # a aplicação Laravel em si
        ├── app/
        │   ├── Http/Controllers/
        │   │   ├── ProductController.php      # CRUD + busca de produtos
        │   │   ├── Auth/                      # controllers do laravel/ui
        │   │   └── Admin/AdminTesteController.php  # vazio, namespace divergente
        │   ├── Http/Requests/StoreUpdateProductRequest.php
        │   ├── Models/Product.php             # fillable + search()
        │   ├── Models/User.php                # duplicado (ver problemas)
        │   └── User.php                       # model usado pelo auth (config/auth.php)
        ├── config/                            # configs padrão do Laravel 7
        ├── database/
        │   ├── factories/                     # Product, User (+ CategoryFactory divergente)
        │   ├── migrations/                    # users, password_resets, failed_jobs, products
        │   └── seeds/                         # DatabaseSeeder (vazio), Products/UsersTableSeeder
        ├── public/                            # entry point + assets já compilados (css/js)
        ├── resources/
        │   ├── js/                            # Vue 2 + ExampleComponent
        │   ├── sass/                          # Bootstrap 4
        │   └── views/                         # welcome, auth, admin/pages/products (Blade)
        ├── routes/web.php                     # rotas web (ver tabela abaixo)
        ├── routes/api.php                     # apenas GET /api/user (auth:api)
        ├── tests/                             # só os ExampleTest padrão
        ├── composer.json / composer.lock
        ├── package.json / package-lock.json
        ├── phpunit.xml
        └── webpack.mix.js                     # Laravel Mix 5
```

Observações sobre a estrutura:

- O `README.md` dentro de `cursos/laravel-repositories/` é o README padrão
  (stock) do esqueleto `laravel/laravel`, não descreve este projeto.
- `laradock/` está versionado como gitlink (commit `ddad361`), mas **não há
  `.gitmodules`** no repositório. Na prática o clone traz a pasta vazia e
  `git submodule update` não tem de onde baixar. Para usar Laradock é preciso
  cloná-lo separadamente (ver [Opção B](#opção-b--docker-com-laradock)).
- `cursos/laravel-repositories/.history/` contém cópias versionadas de
  arquivos `.env` e de `config/app.php` geradas pelo editor — ver o alerta em
  [Segurança](#segurança).

## Stack e versões (dos lockfiles)

| Camada | Tecnologia | Versão travada |
| --- | --- | --- |
| Linguagem | PHP (`composer.json`: `^7.2.5`, ou seja, `< 8.0`) | — |
| Framework | `laravel/framework` | v7.27.0 |
| Auth scaffolding | `laravel/ui` | v2.5.0 |
| HTTP client | `guzzlehttp/guzzle` | 6.5.5 |
| CORS / proxy | `fruitcake/laravel-cors` `^2.0`, `fideloper/proxy` `^4.2` | — |
| Testes | `phpunit/phpunit` | 8.5.8 |
| Faker (dev) | `fzaninotto/faker` (abandonado; sucessor: `fakerphp/faker`) | v1.9.1 |
| Erros (dev) | `facade/ignition` | 2.3.6 |
| Front build | `laravel-mix` (webpack 4.44.2) | 5.0.9 |
| Front | Vue 2.6.12, Bootstrap 4.5.3, jQuery 3, axios 0.19.2 | — |
| Banco | MySQL (padrão do `.env.example`; migrations são agnósticas) | — |

Timezone configurado em `config/app.php`: `America/Sao_Paulo`; locale `en`
(as mensagens de validação customizadas estão em pt-BR).

## Funcionalidades e rotas

Definidas em `cursos/laravel-repositories/routes/web.php`:

| Rota | Nome | Descrição | Proteção |
| --- | --- | --- | --- |
| `GET /` | — | Página `welcome` padrão do Laravel | pública |
| `ANY /products/search` | `products.search` | Busca produtos por nome (`filter`), paginado | **pública** (middleware `auth` comentado no código) |
| `GET /products` | `products.index` | Lista produtos (mais recentes, paginado) | `auth` + `check.is.admin` |
| `GET /products/create` | `products.create` | Formulário de criação | `auth` + `check.is.admin` |
| `POST /products` | `products.store` | Cria produto (nome, preço, descrição, imagem) | `auth` + `check.is.admin` |
| `GET /products/{id}` | `products.show` | Detalhes + botão de deletar | `auth` + `check.is.admin` |
| `GET /products/{id}/edit` | `products.edit` | Formulário de edição | `auth` + `check.is.admin` |
| `PUT/PATCH /products/{id}` | `products.update` | Atualiza produto e troca a imagem | `auth` + `check.is.admin` |
| `DELETE /products/{id}` | `products.destroy` | Exclui produto e a imagem | `auth` + `check.is.admin` |
| `Auth::routes()` | `login`, `logout`, `register`, `password.*` | Auth do `laravel/ui` | — |
| `GET /home` | `home` | `HomeController@index` | — (controller inexistente, ver problemas) |
| `GET /api/user` | — | Retorna o usuário autenticado (`auth:api`) | token |

Detalhes de comportamento:

- **Produto** (`app/Models/Product.php`): tabela `products` com `id`,
  `name` (único), `price` (`double(10,2)`), `image` (nullable, caminho do
  upload), `description` (text) e timestamps. `search($filter)` filtra
  `name LIKE %filter%` e pagina (15 por página, padrão do Laravel).
- **Validação** (`StoreUpdateProductRequest`): `name` obrigatório, 3–255
  caracteres, único em `products`; `description` obrigatória, 3–10000;
  `price` obrigatório no formato `123` ou `123.45`. A regra de imagem está
  declarada para um campo `photo`, mas o formulário envia `image` — a imagem
  **não** é validada (ver problemas).
- **Upload**: a imagem é salva com `$request->image->store('products')` no
  disco padrão e a listagem monta a URL como `storage/<caminho>`. Para a
  imagem aparecer é preciso o disco padrão ser o `public` e o link simbólico
  existir (ver passo a passo).

## Como rodar

Pré-requisitos da época do projeto: PHP 7.2.5–7.4 (o `composer.json` exige
`^7.2.5`), Composer, MySQL e — só se for recompilar os assets — Node/npm
compatíveis com webpack 4 (não há `engines` nem `.nvmrc` no repo; os assets
já compilados estão em `public/css` e `public/js`, então o build de front é
opcional para apenas rodar).

### Opção A — PHP local

```bash
git clone https://github.com/edsonjuniornarvaes/laravel-repositories.git
cd laravel-repositories/cursos/laravel-repositories

cp .env.example .env
composer install
php artisan key:generate
```

Crie o banco (charset `utf8mb4`, collation `utf8mb4_unicode_ci`) e ajuste o
`.env`:

```dotenv
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_repositories
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha

# Necessário para as imagens enviadas ficarem acessíveis em /storage/...
# (config/filesystems.php lê FILESYSTEM_DRIVER; a chave não vem no .env.example)
FILESYSTEM_DRIVER=public
```

Depois:

```bash
php artisan migrate
php artisan storage:link
php artisan serve   # http://localhost:8000
```

Dados de exemplo (opcional): o `DatabaseSeeder` está vazio e não chama
nenhum seeder. Para popular produtos, rode o seeder específico (cria 100
produtos via factory):

```bash
php artisan db:seed --class=ProductsTableSeeder
```

> `UsersTableSeeder` (10 usuários) tende a falhar como está: ele usa
> `App\Models\User`, cuja factory registrada é a vazia de
> `CategoryFactory.php`; a factory completa de usuário está registrada para
> `App\User` em `UserFactory.php`. Ver [Problemas conhecidos](#problemas-conhecidos).

Assets de front (opcional, exige Node da época do webpack 4):

```bash
npm install
npm run dev     # ou: npm run watch / npm run prod
```

### Opção B — Docker com Laradock

Como a pasta `laradock/` do repo é um gitlink sem `.gitmodules`, clone o
Laradock separadamente, ao lado deste repositório:

```bash
git clone https://github.com/Laradock/laradock.git
cd laradock
cp env-example .env
```

No `.env` do Laradock, aponte `APP_CODE_PATH_HOST` para a pasta que contém
este repositório clonado. Suba os containers:

```bash
docker compose up -d nginx mysql phpmyadmin workspace
```

Crie o site do nginx a partir do exemplo do Laradock
(`nginx/sites/laravel.conf.example`), ajustando:

```nginx
server_name laravel-repositories.test;
root /var/www/laravel-repositories/cursos/laravel-repositories/public;
```

(o caminho dentro do container depende de `APP_CODE_PATH_HOST`; ajuste para
apontar para a pasta `public/` da aplicação). Reinicie o nginx
(`docker compose restart nginx`) e adicione ao arquivo `hosts` da sua
máquina (`/etc/hosts` no Linux/macOS,
`C:\Windows\System32\drivers\etc\hosts` no Windows):

```text
127.0.0.1 laravel-repositories.test
```

Dentro do container workspace, instale e configure a aplicação:

```bash
docker compose exec workspace bash
cd /var/www/laravel-repositories/cursos/laravel-repositories
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan storage:link
```

No `.env` da aplicação, dentro do Laradock o host do banco é o nome do
serviço: `DB_HOST=mysql`, `DB_PORT=3306`, e
`APP_URL=http://laravel-repositories.test`. Crie o banco antes pelo
phpMyAdmin ou pelo cliente MySQL do container.

> Nota: o Laradock atual pode não oferecer mais PHP 7.2/7.4 nas imagens
> padrão. Como o `composer.json` limita o PHP a `< 8.0`, escolha uma versão
> de PHP 7.4 no `.env` do Laradock (`PHP_VERSION`) ou atualize o projeto
> antes (ver abaixo).

## Testes

Só existem os testes de exemplo do esqueleto (`tests/Unit/ExampleTest.php` e
`tests/Feature/ExampleTest.php`, que apenas acessa `/` e espera 200). Não há
testes do CRUD de produtos.

```bash
cd cursos/laravel-repositories
vendor/bin/phpunit
```

O `phpunit.xml` usa drivers `array`/`sync` para cache, sessão, fila e mail;
as linhas de SQLite em memória estão comentadas, então o teste de feature
usa a conexão de banco do `.env`.

## Dependências e atualização

**Nenhuma dependência foi atualizada nesta revisão (2026-12-21).** O
ambiente usado para a revisão não tem PHP nem Composer, então qualquer
mudança em `composer.json`/`composer.lock` seria impossível de validar
(instalação, autoload e testes). Atualizar só os pacotes de front também não
foi feito: Laravel Mix 5/webpack 4/Vue 2 são um conjunto acoplado e sem
rodar a aplicação não há como validar o resultado. Em vez de mexer às cegas,
fica registrado o plano:

1. **Ambiente reproduzível primeiro**: PHP 7.4 + Composer + MySQL (ou
   Laradock com `PHP_VERSION=7.4`), `composer install` a partir do lock
   atual e `vendor/bin/phpunit` verde como linha de base.
2. **Corrigir os bugs que quebram rotas** (middleware e `HomeController`
   inexistentes etc.) e adicionar testes de feature do CRUD — sem isso, uma
   atualização de framework não tem rede de segurança.
3. **Subir o Laravel em degraus**, um major por vez (7 → 8 → 9 → …),
   seguindo o guia de upgrade de cada versão e rodando os testes a cada
   passo. No caminho, pacotes da época são substituídos/removidos, por
   exemplo: `fideloper/proxy` e `fruitcake/laravel-cors` (absorvidos pelo
   framework nas versões seguintes), `fzaninotto/faker` →
   `fakerphp/faker`, `facade/ignition` → `spatie/laravel-ignition`,
   factories/seeds no formato antigo (`database/factories` com `$factory->define`,
   `database/seeds`) → classes em `database/factories`/`database/seeders`,
   e os dois models `User` unificados.
4. **Front por último**: Laravel Mix 5/webpack 4/Vue 2/Bootstrap 4 →
   Vite + Vue 3 (ou manter Blade + Bootstrap atual), conforme a necessidade
   real — hoje o Vue só renderiza o `ExampleComponent` de exemplo.
5. Só então travar versões novas nos lockfiles e registrar as versões
   mínimas de PHP/Node (`engines`/`.nvmrc`).

Enquanto isso, trate as versões travadas como **históricas e sem correções
de segurança**: não exponha esta aplicação na internet como está.

## Problemas conhecidos

Encontrados na leitura do código (nenhum foi corrigido nesta revisão, que é
só de documentação):

1. **Middleware `check.is.admin` não existe.** O alias está registrado em
   `app/Http/Kernel.php` apontando para
   `App\Http\Middleware\CheckIsAdminMiddleware`, mas essa classe não está no
   repositório. Como todo o resource `products` usa esse middleware, as
   rotas do CRUD devem falhar ao serem acessadas.
2. **`HomeController` não existe.** A rota `GET /home` aponta para ele, mas
   não há esse controller (o `laravel/ui` normalmente o gera). Login com
   redirecionamento para `/home` quebra.
3. **Busca pública.** `ANY /products/search` está sem `auth` (middleware
   comentado), expondo a listagem/busca de produtos para visitantes,
   enquanto o restante do CRUD exige login.
4. **`Auth::routes()` duplicado.** É chamado duas vezes em `routes/web.php`,
   a segunda com `['register' => false]`. Com rotas duplicadas, o efeito
   real sobre o registro de usuários é ambíguo — verificar antes de confiar
   que o cadastro está fechado.
5. **Dois models de usuário.** `app/User.php` (usado por `config/auth.php` e
   por `UserFactory`) e `app/Models/User.php` (usado por `UsersTableSeeder`
   e pela factory vazia de `CategoryFactory.php`) coexistem e são classes
   distintas para a mesma tabela.
6. **`CategoryFactory.php` divergente.** Não define categoria nenhuma:
   registra uma factory vazia para `App\Models\User`. Não há model nem
   migration de categorias no projeto.
7. **Seeders não conectados.** `DatabaseSeeder` não chama
   `ProductsTableSeeder` nem `UsersTableSeeder`; `php artisan db:seed`
   sozinho não popula nada.
8. **Validação de imagem no campo errado.** A regra é `'photo' => 'nullable|image'`,
   mas o formulário e o controller usam o campo `image`. Uploads não são
   validados como imagem.
9. **Regra `unique` sem interpolar o id.** Em `StoreUpdateProductRequest`,
   `'unique:products,name,{$id},id'` usa aspas simples: o `{$id}` vai literal
   para a regra, então editar um produto mantendo o nome tende a falhar na
   validação de unicidade.
10. **Erros no `ProductController`:**
    - `return redirect()->back;` (sem `()`) em `show`, `edit`, `update` e
      `destroy` quando o produto não existe — não redireciona.
    - `update` redireciona para a rota inexistente `produts.index` (typo).
    - `edit` passa só `compact('id')` para a view, mas
      `admin/pages/products/edit.blade.php` espera `$product` (e ainda inclui
      um trecho de paginação `$products->appends(...)` copiado da listagem).
    - `update` usa `$request->all()` em vez de campos selecionados (o
      `$fillable` do model limita o estrago, mas é frágil).
11. **`AdminTesteController` vazio e com namespace divergente** (arquivo em
    `app/Http/Controllers/Admin/`, namespace `App\Http\Controllers`), sem
    nenhuma rota apontando para ele.
12. **Disco de upload vs. URL da view.** Sem `FILESYSTEM_DRIVER=public`, a
    imagem vai para `storage/app/products` (disco `local`) e a URL
    `storage/...` da listagem não a encontra.
13. **`laradock/` é gitlink sem `.gitmodules`** — a pasta vem vazia no clone
    (ver [Estrutura](#estrutura-do-repositório)).
14. **Sem CI, sem `LICENSE`** (o `composer.json` declara MIT, mas não há
    arquivo de licença) e sem testes além dos de exemplo.

## Segurança

- **`.env` versionado em `.history/`:** há 10 cópias de `.env` de setembro
  de 2020 em `cursos/laravel-repositories/.history/`, com valores preenchidos
  (incluindo `APP_KEY` e credenciais de serviços da época; os valores não
  são reproduzidos aqui). Trate essas chaves como vazadas: rotacione/
  revogue o que ainda existir e, se o repositório for público ou
  compartilhado, remova os arquivos do histórico (ex.: `git filter-repo`) —
  apagar num commit novo não basta. O `.gitignore` da aplicação já ignora
  `.env` e `.history/`, mas os arquivos já estavam versionados.
- `UsersTableSeeder` traz, comentado, um usuário de exemplo com senha fraca
  em texto puro; `UserFactory` usa o hash padrão do esqueleto Laravel
  (senha conhecida). Não use nenhum dos dois fora de ambiente local de
  estudo.
- A busca de produtos é pública e o CRUD depende de um middleware que não
  existe (itens 1 e 3 acima): não suba esta aplicação para a internet sem
  corrigir isso e atualizar o framework.

## Licença

O `composer.json` da aplicação declara `MIT` (herdado do esqueleto
`laravel/laravel`), mas não há arquivo `LICENSE` neste repositório.

---

Projeto de estudo de Edson Junior de Andrade Narvaes.
