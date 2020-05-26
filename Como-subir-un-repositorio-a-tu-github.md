tienes que ver si esta enlazado a un repositorio
se puede ver asi

```
git remote -v
```

si esta enlazado a un repositorio que no es el tuyo, lo puedes borrar asi

```
git remote remove origin
```

y para agregar tu repositorio

```
git remote set-url origin [link de tu repositorio]
```

de ahi solo hacer lo tipico, agregar los archivos y hacer commit si no lo has hecho y hacer un push

```
git add .
git commit -m 'un comentario'
git push origin master
```
