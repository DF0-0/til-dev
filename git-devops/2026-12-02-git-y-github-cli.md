# Configuración inicial de Git y GitHub CLI

**Fecha:** 2026-12-02  
**Categoría:** Git & DevOps

## Qué aprendí
Antes de hacer commits desde un equipo nuevo conviene configurar identidad global y rama principal por defecto, y conectar `gh` (GitHub CLI) como gestor de credenciales para trabajar con repositorios sin contraseñas manuales.

## Comandos clave

```bash
git config --global user.name "David Farias"
git config --global user.email "davidafariasf@gmail.com"
git config --global init.defaultBranch main

gh auth login -h github.com -p https -w
gh auth setup-git
```

## Verificación rápida

```bash
git config --global --list
gh auth status
```
