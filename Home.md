This project provides a robust Docker Compose setup for running MariaDB with advanced features like multi-database support, custom configuration, backup scripts, and automated maintenance.

## Features

- **Multi-database support:** Easily create up to five databases with individual passwords.
- **Custom MariaDB configuration:** Override defaults using `my_custom.cnf`.
- **Persistent storage:** Data is stored in a Docker volume (`mariadb_data`).
- **Custom entrypoint:** Initialization logic via `entrypoint.sh`.
- **Backup and restore scripts:** Automate backups with `backup.sh`, restore with `restore.sh`, and manage logs.
- **Maintenance scripts:** Clean up old backups and binlogs with `cleanup_backups.sh` and `cleanup_binlogs.sh`.
- **Logging:** All major operations log to the `logs/` directory.
- **Health checks:** Monitor container health with `health_check.sh`.
- **External network support:** Easily connect to other containers via the `web` network.
- **Environment variable configuration:** All credentials and settings are managed via environment variables.

## File Overview

- `docker-compose.yml` — Main Docker Compose configuration.
- `Dockerfile.mariadb` — Custom MariaDB Dockerfile.
- `entrypoint.sh` — Container initialization script.
- `my_custom.cnf` — Custom MariaDB configuration.
- `backup.sh`, `restore.sh` — Backup and restore scripts.
- `cleanup_backups.sh`, `cleanup_binlogs.sh` — Maintenance scripts.
- `health_check.sh` — Health check script.
- `lib/` — Helper scripts (e.g., `logging.sh`).
- `logs/` — Log files for all major operations.
- `README.md` — Project documentation and usage instructions.

## Maintenance & Automation

- **Backups:** Run `backup.sh --full` to create database backups.
- **Restores:** Use `restore.sh` to restore from backups.
- **Cleanup:** Automate log and backup cleanup with provided scripts.
- **Health Checks:** Use `health_check.sh` for container status.

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License. See `LICENSE` for details.

---

For more details, see the [README.md](README.md) in the repository.
