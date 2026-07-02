# ARCA VOLEY

Este repositorio contiene el marcador digital "ARCA VOLEY" (index.html).

Instrucciones rápidas

1) He añadido un workflow (/.github/workflows/deploy-pages.yml) que publicará el repositorio en la rama gh-pages cuando haya push en main.
2) Si GitHub requiere que autorices Actions, por favor habilita Actions en Settings → Actions. Si no aparece, el workflow se ejecutará automáticamente.
3) Si el workflow falla por permisos al configurar Pages, puedes ejecutar localmente este comando con tu token para forzar la configuración:

   curl -X PUT \
     -H "Authorization: token $GITHUB_TOKEN" \
     -H "Accept: application/vnd.github+json" \
     https://api.github.com/repos/ODA1101/ARCA-VOLEY/pages \
     -d '{"source":{"branch":"gh-pages","path":"/"}}'

URL esperada después del despliegue:
https://ODA1101.github.io/ARCA-VOLEY/
