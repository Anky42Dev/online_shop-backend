# Local security setup

Copy `.env.example` to `.env`, then set your own database credentials, admin credentials and JWT signing secret; use a distinct, randomly generated secret of sufficient length for the configured JWT algorithm. Configure SMTP only with newly issued credentials authorized for this development environment.

Do not use real customer data. Do not deploy with an empty secret or default administrator password. Do not share `.env`. Treat any previously committed credentials as exposed: rotate them at their issuing service and revoke old JWT signing material. Removing files in the latest commit does not remove copies in Git history or forks.

After configuring your local file, run `docker compose up --build`. Use only a local development environment. Verify login, mail and database connectivity after rotation. Coordinate changes with the upstream project maintainers.
