# {{name}}

Репозиторій клієнтського вебпроєкту {{name}}.

## Тимчасова сторінка

Статичний HTML у `public/`, без збірки та фреймворків.

## Локальний запуск

```bash
pnpm dlx wrangler@4.169.1 dev --port 8787
```

## Розгортання

Авторизуйтеся через `pnpm dlx wrangler@4.169.1 login`, перевірте акаунт через `pnpm dlx wrangler@4.169.1 whoami` та встановіть `CLOUDFLARE_ACCOUNT_ID` для клієнтського акаунта.

```bash
pnpm dlx wrangler@4.169.1 deploy --dry-run
pnpm dlx wrangler@4.169.1 deploy
```

Після активації DNS підключіть `{{name}}` як Custom Domain у налаштуваннях Worker. Не використовуйте акаунт іншого проєкту. Перед запуском фінального сайту видаліть тимчасовий `noindex`.

GIT
```bash
git remote set-url origin git@github-rudchyk-tech:rudchyk-tech/coming-soon.git
git ls-remote origin
git push --set-upstream origin main
```