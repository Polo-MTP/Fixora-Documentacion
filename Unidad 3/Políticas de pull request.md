# Políticas de pull request

Cómo entra el código a los repositorios de Fixora: plantilla, checklists de revisión, aprobación, protección de ramas, revisiones automáticas y resolución de conflictos (rúbrica de la Unidad 3, «Aplicación de políticas de pull request»).

Aplica a los tres repositorios: [Fixora-Api](https://github.com/Polo-MTP/Fixora-Api), [Fixora-Frontend](https://github.com/Polo-MTP/Fixora-Frontend) y [Fixora-Android](https://github.com/Polo-MTP/Fixora-Android).

## 1. Todo cambio entra por pull request

- Nadie sube directo a `develop` ni a `main`.
- Cada tarea de Plane tiene su rama: `feature/`, `bugfix/` o `hotfix/` seguido del ID y una descripción corta (`feature/API-80-horarios-14-dias`). Sale de `develop` y vuelve a `develop` por pull request.
- A `main` solo entran ramas `release/vX.Y.Z` (una versión) y `hotfix/…` (una corrección urgente).
- Un pull request por tarea. Si un PR junta varias tareas, lleva un commit por tarea.

## 2. Plantilla de pull request

Al abrir un PR en GitHub, la descripción ya trae la plantilla (`.github/pull_request_template.md`). Tiene dos partes.

**La llena quien abre el PR:**

1. **Descripción de los cambios:** qué hace y qué problema resuelve.
2. **Vinculación con Plane:** la tarea (`API-XX`, `FRONTENDAN-XX` o `ANDROID-XX`).
3. **Pruebas realizadas:** pruebas unitarias, verificación en local y, según el repositorio, prueba en navegador, en celular o contra la base de datos.
4. **Capturas o videos:** si cambia algo visual.

**La llena quien revisa** (checklist de revisión):

- [ ] El cambio hace lo que pide la tarea de Plane, sin cosas de más.
- [ ] Las revisiones automáticas están en verde.
- [ ] Hay pruebas nuevas o actualizadas para lo que cambió, o el PR explica por qué no aplican.
- [ ] No hay contraseñas, llaves ni tokens en el código, y no quedaron `console.log` o `println` de depuración.
- [ ] Los nombres y comentarios se entienden; los textos que ve el usuario están en su lugar.
- [ ] Si cambia un endpoint, se actualizó `docs/openapi.yaml` (API) o el uso del endpoint en la app y el portal.
- [ ] Si hubo conflictos, se resolvieron como dice la sección 6 y se volvieron a correr las pruebas.

Cada repositorio agrega en su plantilla las casillas propias de su área: migraciones en la API, navegador y diseño responsivo en el portal, y celular y textos en `strings.xml` en Android.

## 3. Aprobación

- Todo PR hacia `develop` o `main` necesita **una aprobación** de otro integrante con permisos de escritura. GitHub no deja que el autor apruebe su propio PR.
- **Quién revisa:** Misael Trejo Pérez revisa y aprueba los PRs de los tres repositorios. Si el PR es suyo, lo aprueba otro integrante con permisos. En Android, donde trabaja una sola persona, el administrador puede usar la excepción de aprobación de la sección 4, y el PR lo deja escrito.
- Quien revisa marca su checklist antes de aprobar. Si pide cambios, el autor los sube a la misma rama y vuelve a pedir revisión.
- Si un PR depende de otro (por ejemplo, la app necesita un endpoint nuevo de la API), su descripción dice de cuál y en qué orden unirlos.

## 4. Protección de las ramas principales

Configurado en cada repositorio con *rulesets* de GitHub (Settings → Rules):

| Regla | `develop` | `main` |
| --- | :---: | :---: |
| Pull request obligatorio con 1 aprobación | Sí | Sí |
| Revisión «Formato de PR y commits» en verde | Sí | Sí |
| Revisión «Pruebas, lint y compilación» en verde (solo Android) | Sí | Sí |
| Unir solo con squash | Sí | Sí |
| Prohibido el push forzado | Sí | Sí |
| Prohibido borrar la rama | Sí | Sí |
| Solo ramas `release/*` o `hotfix/*` | — | Sí (lo revisa el workflow de formato) |

Además, en los tres repositorios la rama se borra sola al unir el PR. El administrador del repositorio puede saltarse la regla de aprobación (por una emergencia, o cuando no hay otro integrante que pueda revisar); las demás reglas, como el formato y el squash, no tienen excepción. GitHub deja registrado en el PR quién lo unió.

## 5. Revisiones automáticas

| Revisión | Repositorios | Qué revisa |
| --- | --- | --- |
| **Formato de PR y commits** (workflow Conventional Commits) | Los tres | Nombre de la rama, título del PR y que cada commit siga `tipo(ámbito): descripción (ID)` |
| **Pruebas, lint y compilación** (workflow Android CI) | Android | Pruebas unitarias, cobertura, lint y compilación del APK |
| Hook local `commit-msg` | Los tres | El mismo formato de commits, antes de hacer el commit en la computadora |

## 6. Resolución de conflictos

Un PR tiene conflictos cuando `develop` cambió las mismas líneas desde que se creó la rama. Lo resuelve **el autor del PR**, en su rama, nunca en GitHub sobre `develop`.

### Caso normal: la rama quedó atrás de `develop`

```bash
git fetch origin
git switch feature/ANDROID-XX-descripcion
git rebase origin/develop
# Git se detiene en cada archivo con conflicto: se edita, se deja la versión correcta y
git add <archivo>
git rebase --continue
```

Después de resolver:

1. Se vuelven a correr las pruebas, el lint y la compilación en local.
2. Se sube con `git push --force-with-lease`, que solo reemplaza la rama si nadie más la cambió.
3. Se explica en el PR qué se resolvió y cómo.

### Cómo decidir qué queda

- **Cada lado agregó algo distinto** en el mismo lugar: se quedan los dos. Ejemplo real: en Android#57 el formulario chocó con #52 porque uno agregó el aviso de dirección lejana y el otro los horarios del día; se dejaron ambos.
- **Los dos cambiaron lo mismo:** se combina la intención de ambos. Ejemplo real: en Android#58, #55 había agregado el aviso de «la cita todavía no se puede empezar» y #58 cambió el botón por el de deslizar; quedó el botón de deslizar con el texto y el bloqueo de la cita.
- **Un archivo generado o un número de versión:** se queda el de `develop`.
- Si no está claro, se pregunta al autor del otro cambio antes de decidir.

### Caso especial: ramas encadenadas y squash

Cuando un PR sale de la rama de otro PR (por ejemplo, Api#67 salía de la rama de Api#66) y el primero se une con squash, el commit original ya no existe en `develop` y el segundo PR marca conflictos aunque no haya cambios nuevos. Se pasa solo el commit propio encima de `develop`:

```bash
git rebase --onto origin/develop origin/feature/API-75-tecnico-ocupado feature/API-76-cita-sin-alarma
```

Así se resolvieron Api#67, #68, #69 y #71, y Android#55, #56 y #59, el 4 de diciembre de 2026. Para evitarlo, conviene unir cada PR de una cadena en orden y rebasar el siguiente en cuanto se une el anterior.

## 7. Después de unir

- La tarea de Plane pasa a *Done*.
- Si el PR corrige un defecto, se marca como resuelto en el registro de defectos.
- Si afecta a otro repositorio (por ejemplo, un endpoint nuevo), se avisa a esa área.
