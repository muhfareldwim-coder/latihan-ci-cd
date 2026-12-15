# latihan-ci-cd

Proyek latihan Automasi CI/CD dengan GitHub Actions.

## Menjalankan lint dan test secara lokal

```bash
pip install -r requirements.txt
python -m ruff check .
python -m black --check .
python -m pytest --cov=. --cov-fail-under=80
```

## Ringkasan pipeline CI

Workflow `.github/workflows/ci.yml` berjalan pada setiap push dan pull request ke `main`:
1. Lint dengan Ruff
2. Format check dengan Black
3. Test dengan pytest beserta coverage

Branch `main` dilindungi ruleset: perubahan harus lewat pull request dan check `quality` harus lolos sebelum merge.

## Threshold coverage

Coverage minimal 80% (`--cov-fail-under=80`). Di bawah itu pipeline gagal.
tes push langsung
