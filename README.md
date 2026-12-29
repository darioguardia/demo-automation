# DEMO-AUTOMATION-PLAYWRIGHT

Proyecto de práctica de automatización de pruebas con [Playwright](https://playwright.dev/) y TypeScript. Incluye:

- **Pruebas de UI** con el patrón Page Object Model (POM).
- **Pruebas de API** (GET, POST, PUT, DELETE y lectura de headers).
- **Verificación cruzada API vs. UI.**
- **Integración continua** con GitHub Actions y Azure Pipelines.

## Sitios bajo prueba

| Sitio | Uso |
|---|---|
| [SauceDemo](https://www.saucedemo.com/) | Login y carrito |
| [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html) | API REST de reservas |
| [Demoblaze](https://demoblaze.com/) | Comparación API vs. UI |

Son sitios públicos de demostración: los datos y la disponibilidad pueden cambiar sin aviso.

## Requisitos

- [Node.js](https://nodejs.org/) (versión LTS recomendada)
- npm
- Acceso a internet

## Instalación

```bash
git clone https://github.com/darioguardia/demo-automation.git
cd demo-automation
npm ci
npx playwright install --with-deps
```

`--with-deps` instala también las dependencias del sistema operativo. Está pensado principalmente para distribuciones basadas en Debian/Ubuntu; en otras, usar `npx playwright install` e instalar las librerías faltantes a mano.

## Ejecución

| Comando | Qué hace |
|---|---|
| `npx playwright test` | Ejecuta todas las pruebas |
| `npx playwright test tests/CartVerification.spec.ts` | Solo la prueba de UI |
| `npx playwright test tests/ApiTest.spec.ts --workers=1` | Solo las pruebas de API, en orden |
| `npx playwright test -g "POST"` | Las pruebas cuyo nombre contiene "POST" |
| `npx playwright test --headed` | Muestra el navegador |
| `npx playwright test --ui` | Abre el modo interactivo |
| `npx playwright test --debug` | Depura paso a paso |
| `npx playwright show-report` | Abre el último reporte HTML |

En local el reporte HTML se abre automáticamente al terminar y deja la terminal ocupada; se cierra con `Ctrl+C`.

## Estructura

```
demo-automation/
├── .github/workflows/playwright.yml   # Pipeline de GitHub Actions
├── pages/                             # Page Objects
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   └── CartPage.ts
├── tests/
│   ├── ApiTest.spec.ts                # Pruebas de API y API vs. UI
│   └── CartVerification.spec.ts       # Prueba E2E del carrito
├── screenshots/                       # Capturas de la prueba del carrito
├── playwright-report/                 # Reportes HTML y JUnit
├── azure-pipelines.yml                # Pipeline de Azure DevOps
├── playwright.config.ts               # Configuración de Playwright
└── package.json
```

## Page Objects

Cada página encapsula sus localizadores y acciones, de modo que un cambio en la interfaz se corrige en un solo lugar.

| Clase | Elementos | Métodos |
|---|---|---|
| `LoginPage` | Usuario, contraseña, botón de login | `navigate()`, `logIn(usuario, clave)` |
| `HomePage` | Título, botones agregar/quitar mochila, ícono del carrito | `backpackAddToCart()`, `goToCart()` |
| `CartPage` | Enlace del producto "mochila" | Sin métodos |

## Pruebas

### Carrito (`CartVerification.spec.ts`)

La prueba `Verification of Cart TEST2`:

1. Abre SauceDemo y captura la pantalla (`00-pre-login.png`).
2. Inicia sesión con `standard_user` / `secret_sauce` y captura (`01-login-exitoso.png`).
3. Comprueba el título "Swag Labs".
4. Agrega la mochila al carrito.
5. Verifica que el contador muestre `1` y que aparezca el botón para quitarla.
6. Va al carrito y captura (`02-producto-agregado.png`).
7. Comprueba que el producto sea "Sauce Labs Backpack".

Las capturas se sobrescriben en cada ejecución.

### API (`ApiTest.spec.ts`)

| Prueba | Petición | Validaciones |
|---|---|---|
| `GET ` | `GET /booking/5` | Sin aserciones: guarda los datos de la reserva |
| `GET ASSERTION` | `GET /booking/5` | Estado 200 y datos iguales a los guardados por `GET ` |
| `GET API VS UI` | `GET api.demoblaze.com/entries` | El título del primer producto coincide con el de la web |
| `POST` | `POST /booking` | Estado 200 y cuerpo de la reserva creada |
| `PUT` | `PUT /booking/2` | Estado 200 y cambios confirmados con un GET |
| `DELETE` | `DELETE /booking/6` | Estado 201 y luego 404 al consultarla |
| `FETCH` | `GET /booking/3` | Headers `server` y `x-powered-by`, y un total de 10 headers |

## Configuración (`playwright.config.ts`)

| Opción | Valor |
|---|---|
| Navegador | Chromium (Desktop Chrome) |
| Paralelismo | `fullyParallel: true`; 1 worker en CI |
| Reintentos | 2 en CI, 0 en local |
| `test.only` | Hace fallar la ejecución en CI |
| `baseURL` | `https://restful-booker.herokuapp.com/booking` |
| Modo headless | Activado |
| Screenshots y trace | Siempre |
| Video | Se conserva solo si la prueba falla |
| Atributo de test id | `data-test` |
| Reporters | HTML, GitHub y JUnit (`playwright-report/JunitReport.xml`) |

Las rutas de las pruebas empiezan con `/` (por ejemplo, `/booking/5`), así que reemplazan el `/booking` de la `baseURL` en lugar de duplicarlo.

Firefox, WebKit, móviles, Edge y Chrome están comentados y se pueden habilitar en `projects`.

## Integración continua

### GitHub Actions

Se ejecuta en cada push o pull request a `main` o `master`, sobre Ubuntu y Node LTS. Instala dependencias y navegadores, corre las pruebas y publica `playwright-report` como artefacto durante 30 días. El límite del job es de 60 minutos.

### Azure Pipelines

Se ejecuta con cambios en `main`, sobre Ubuntu y Node 20.x. Además de correr las pruebas, publica el reporte HTML como artefacto y los resultados JUnit en la pestaña de pruebas, incluso si hay fallos.

## Limitaciones conocidas

- **Dependencia entre pruebas:** `GET ASSERTION` usa variables que llena `GET `. En paralelo pueden ejecutarse en procesos distintos y fallar.
- **`DELETE` no es repetible:** una vez borrada la reserva 6, las siguientes ejecuciones (y los reintentos) pueden fallar hasta que la API restablezca sus datos.
- **Datos compartidos:** otras personas pueden modificar las reservas de Restful-Booker.
- **`FETCH` es frágil:** depende del servidor y de la cantidad exacta de headers.
- **Headers globales:** `extraHTTPHeaders` envía `Authorization`, `Accept` y `Content-Type` también a SauceDemo y Demoblaze desde el navegador.
- **Credenciales en el código:** son de demostración. En un proyecto real deben ir en variables de entorno o secretos del CI.


