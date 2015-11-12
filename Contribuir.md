## Reglas para contribuir

1. Respeta el `.editorconfig`.
2. Documenta con Yard.
3. Marcar con la etiqueta `WIP` los PRs que no están listos.
4. Abre un issue, antes de enviar un PR que no esté en el sprint actual (Ready en Waffle).  
5. Checar las [tareas en Waffle](https://waffle.io/CodeandoMexico/infobazooka).  

## Cómo hacer ramas sin conflictos

```bash
git checkout master
git fetch
git pull origin master
git checkout -b nuevo-feature
git add .; git commit -m "Lo que sea"
git fetch; git rebase -i origin/master
git push
```