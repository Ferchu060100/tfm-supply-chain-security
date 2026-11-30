# Fase 8. Implementación y validación del control de admisión en Kubernetes

## 1. Introducción

La octava fase del proyecto aborda la integración de mecanismos de verificación de la cadena de suministro de software en el proceso de admisión de cargas de trabajo en Kubernetes.

El objetivo es impedir que se desplieguen imágenes de contenedor que no dispongan de las evidencias de seguridad establecidas. Para ello, se incorpora Sigstore Policy Controller como componente encargado de evaluar las firmas criptográficas y las atestaciones asociadas a las imágenes antes de permitir su admisión en el clúster.

La implementación contempla tres condiciones de confianza:

- Existencia de una firma criptográfica válida mediante Cosign.
- Existencia de una atestación de provenance con predicado SLSA.
- Existencia de una atestación SBOM en formato CycloneDX.

La evaluación se realiza mediante escenarios positivos y negativos, utilizando imágenes identificadas por su digest SHA-256 para garantizar que las verificaciones corresponden a versiones concretas e inmutables de los artefactos.

## 2. Entorno de implementación

La infraestructura utilizada para esta fase está compuesta por los siguientes elementos:

| Componente | Tecnología | Función |
|---|---|---|
| Repositorio | GitHub | Almacenamiento del código y configuración |
| Automatización | GitHub Actions | Construcción y generación de evidencias |
| Registro OCI | GitHub Container Registry (GHCR) | Almacenamiento de imágenes y atestaciones |
| Firma | Cosign | Firma y verificación criptográfica de imágenes |
| Provenance | GitHub Artifact Attestations | Generación y verificación de evidencias de procedencia |
| SBOM | CycloneDX | Representación de componentes de software |
| Kubernetes | kind | Clúster local de pruebas |
| Control de admisión | Sigstore Policy Controller | Aplicación de políticas de seguridad |

El clúster local se utiliza como entorno experimental para comprobar el comportamiento de las políticas antes de permitir el despliegue de los contenedores.

Las configuraciones de admisión se mantienen en:

`policies/fase-08/clusterimagepolicies.yaml`

## 3. Configuración del control de admisión

Se instaló Sigstore Policy Controller en el clúster kind y se configuraron tres recursos ClusterImagePolicy.

Cada política establece una condición de confianza independiente:

| Política | Condición exigida |
|---|---|
| `tfm-require-cosign-signature` | Firma Cosign válida |
| `tfm-require-slsa-provenance` | Provenance con predicado SLSA |
| `tfm-require-cyclonedx-sbom` | Atestación SBOM CycloneDX |

Las políticas se sometieron a una validación mediante `kubectl apply --dry-run=server`, obteniéndose respuestas satisfactorias del servidor Kubernetes para los tres recursos.

Posteriormente, se realizaron solicitudes de admisión para comprobar el comportamiento efectivo del webhook ante imágenes que cumplían o incumplían las condiciones establecidas.

La validación de los recursos de política y las pruebas de admisión permitieron comprobar tanto la aceptación de imágenes verificadas como el rechazo de imágenes que no satisfacían los requisitos de confianza.

## 4. Escenario positivo: admisión de una imagen verificada

El escenario positivo tiene como finalidad comprobar que una imagen que dispone de firma y atestaciones válidas puede superar las políticas de admisión.

La imagen utilizada fue:

**Repositorio:** `ghcr.io/ferchu060100/tfm-supply-chain-security`

**Digest:**

`sha256:fcfb40537b53c74862a6b1e5f485b642ffc5c470559c57ec7846ee5b5f33fb0c`

### 4.1. Verificación de la firma

Se ejecutó Cosign para verificar la firma de la imagen mediante su digest, utilizando la identidad OIDC correspondiente al workflow de GitHub Actions y el emisor de tokens de GitHub.

La verificación confirmó:

- Validación de las claims de firma.
- Comprobación de la entrada correspondiente en el registro de transparencia.
- Validación del certificado de firma mediante las autoridades de certificación de confianza.

Resultado: **verificación satisfactoria**.

Evidencia: `22-positive-cosign-verification.txt`.

### 4.2. Verificación de provenance SLSA

Se utilizó GitHub CLI mediante `gh attestation verify`, consultando las atestaciones almacenadas en el registro OCI.

Se especificaron el repositorio de origen, el tipo de predicado SLSA, la identidad del certificado y el emisor OIDC.

La salida JSON se examinó adicionalmente mediante `jq`, comprobando:

- Existencia de al menos una atestación.
- Correspondencia del predicado con `https://slsa.dev/provenance/v1`.
- Correspondencia del digest SHA-256 del subject con la imagen evaluada.

Resultado: **una atestación SLSA verificada**.

Evidencias:

- `23-positive-slsa-verification.json`
- `23-positive-slsa-verification.txt`

### 4.3. Verificación de la atestación SBOM

Se realizó una comprobación equivalente para el predicado `https://cyclonedx.org/bom`.

La verificación confirmó la existencia de una atestación válida y su correspondencia con el digest de la imagen.

También se validó estructuralmente el documento JSON obtenido y la correspondencia del digest del subject.

Resultado: **una atestación CycloneDX verificada**.

Evidencias:

- `24-positive-sbom-verification.json`
- `24-positive-sbom-verification.txt`

### 4.4. Admisión en Kubernetes

Durante la experimentación se registró un primer intento de admisión que fue rechazado por el webhook. La respuesta indicó que no se encontraron firmas para el digest utilizado en aquella solicitud:

`sha256:906896b46b429b2566b207aebdc4e9999966af127eb096c0f3423d0a8908f485`

Posteriormente, una verificación independiente mediante Cosign sobre ese digest obtuvo un resultado satisfactorio. Por tanto, las evidencias disponibles permiten documentar el rechazo inicial, pero no establecer de forma concluyente su causa raíz.

Para la ejecución positiva definitiva se utilizó un nuevo digest:

`sha256:fcfb40537b53c74862a6b1e5f485b642ffc5c470559c57ec7846ee5b5f33fb0c`

Tras verificar independientemente su firma Cosign y sus atestaciones SLSA y CycloneDX, se aplicó el manifiesto:

`docs/evidencias/fase-08/05-positive-admission.yaml`

El servidor Kubernetes permitió crear el Pod `signed-image-admission-test` en el namespace `supply-chain-demo`.

El resultado de la ejecución confirmó:

- Creación satisfactoria del Pod.
- Estado del contenedor: Running.
- Disponibilidad: Ready 1/1.
- Ausencia de reinicios durante la comprobación.

Por tanto, el escenario positivo demostró que la imagen identificada por el digest evaluado pudo superar el control de admisión y alcanzar el estado operativo esperado.

Evidencias principales:

- `05-positive-admission.txt`: primer intento de admisión.
- `05-positive-admission-rerun.txt`: ejecución satisfactoria.
- `05-positive-admission.yaml`: manifiesto Kubernetes.
- `25-positive-admission-verification-summary.txt`: resumen de las verificaciones y del resultado final.

**Resultado: escenario positivo superado.**

## 5. Escenarios negativos de admisión

Para comprobar que las políticas no se limitaban a permitir despliegues, se ejecutaron tres pruebas negativas. Cada escenario se diseñó para evaluar el rechazo asociado a una condición de confianza incumplida.

En los escenarios N2 y N3 se verificó previamente la presencia de las restantes evidencias de seguridad, permitiendo aislar la condición evaluada.

En N1 se confirmó la ausencia de firma Cosign válida y el rechazo de la solicitud por la política correspondiente. Las evidencias conservadas no permiten acreditar independientemente la presencia de las otras dos atestaciones para esa misma imagen.

### 5.1. N1: rechazo por ausencia de firma

El primer escenario evalúa el comportamiento del controlador frente a una imagen construida sin disponer de una firma Cosign válida.

Se realizó la construcción de la imagen sin incorporar el proceso de firma y se intentó desplegarla en Kubernetes.

La ausencia de firma fue comprobada mediante las herramientas de verificación y la respuesta del controlador de admisión.

El controlador rechazó la solicitud mediante la política:

`tfm-require-cosign-signature`

La respuesta del webhook indicó que no se encontraron firmas válidas para la imagen evaluada.

La comprobación posterior confirmó que el Pod no había sido creado.

Esta prueba demuestra que la ausencia de una firma válida impide la admisión de la imagen bajo las condiciones configuradas.

**Resultado: prueba negativa superada.**

Evidencias principales:

- `06-n1-build-imagen-sin-firma.png`
- `07-cosign-no-signature.txt`
- `07-n1-cosign-sin-firma.png`
- `08-negative-no-signature.yaml`
- `08-negative-admission-no-signature.txt`
- `08-n1-rechazo-admision-sin-firma-ni-atestaciones.png`

### 5.2. N2: rechazo por ausencia de provenance SLSA

El segundo escenario comprueba que una imagen puede disponer de firma y atestación SBOM y, aun así, ser rechazada cuando no dispone de una provenance SLSA válida.

La imagen utilizada se identificó mediante el siguiente digest:

`sha256:2b9af59c0937ce49b2153d642352bf3f3bea0105a89446050b94bfac47624e7a`

Las verificaciones independientes permitieron confirmar:

- Firma Cosign válida.
- Atestación CycloneDX disponible y verificada.
- Ausencia de una atestación con predicado `https://slsa.dev/provenance/v1`.

La verificación de la atestación SBOM se realizó tanto desde el registro OCI como mediante GitHub API. Ambas consultas devolvieron una atestación válida.

Los resultados estructurados se conservaron en archivos JSON y se validaron mediante `jq`.

Al intentar desplegar la imagen, el webhook rechazó la solicitud mediante:

`tfm-require-slsa-provenance`

La respuesta identificó que no existía una atestación coincidente con el predicado SLSA requerido. El Pod no llegó a crearse.

Esta prueba demuestra que la firma y el SBOM no sustituyen la necesidad de disponer de una provenance válida cuando esta condición se establece como requisito de admisión.

**Resultado: prueba negativa superada.**

Evidencias principales:

- `09-n2-image-manifest-inspect.txt`
- `10-n2-no-slsa-verification.txt`
- `11-n2-cosign-verification.txt`
- `12-n2-sbom-verification.txt`
- `12-n2-sbom-verification-oci.json`
- `12-n2-sbom-verification-github.json`
- `13-n2-negative-no-slsa.yaml`
- `13-n2-negative-no-slsa.txt`
- `09-n2-workflow-sin-provenance-slsa.png`
- `13-n2-rechazo-admision-sin-slsa.png`

### 5.3. N3: rechazo por ausencia de atestación SBOM

El tercer escenario evalúa el rechazo de una imagen que dispone de firma y provenance SLSA válidas, pero carece de una atestación SBOM CycloneDX.

La imagen evaluada se identificó mediante:

`sha256:115a6b2d1a01ec6065daaf5ecc962be90e17624090022efaaa9574e589aa068c`

Las comprobaciones realizadas permitieron confirmar:

- Firma Cosign válida.
- Provenance SLSA verificada.
- Ausencia de una atestación con predicado `https://cyclonedx.org/bom`.

La verificación de la provenance se realizó mediante GitHub CLI, utilizando el repositorio, la identidad OIDC y el emisor correspondientes.

La solicitud de despliegue fue rechazada por la política:

`tfm-require-cyclonedx-sbom`

El webhook indicó expresamente que no existían atestaciones coincidentes con el predicado CycloneDX requerido.

La comprobación posterior confirmó que el Pod no había sido creado.

Esta prueba demuestra que la firma y la provenance SLSA no sustituyen la necesidad de disponer de una atestación SBOM cuando esta condición se establece como requisito de admisión.

**Resultado: prueba negativa superada.**

Evidencias principales:

- `15-n3-image-manifest-inspect.txt`
- `16-n3-image-digest.txt`
- `17-n3-cosign-verification.txt`
- `18-n3-slsa-verification.json`
- `19-n3-no-sbom-attestation.txt`
- `20-n3-negative-no-sbom.yaml`
- `20-n3-negative-admission.txt`
- `14-n3-workflow-sin-atestacion-sbom.png`

## 6. Resumen de resultados experimentales

La siguiente tabla consolida los resultados obtenidos durante la evaluación.

| Escenario | Firma Cosign | Provenance SLSA | SBOM CycloneDX | Admisión |
|---|---|---|---|---|
| Positivo | Válida | Válida | Válida | Permitida |
| N1 | Ausente | No acreditada | No acreditada | Rechazada |
| N2 | Válida | Ausente | Válida | Rechazada |
| N3 | Válida | Válida | Ausente | Rechazada |

Los resultados muestran que el control de admisión permite distinguir entre imágenes que cumplen las condiciones configuradas y aquellas que presentan carencias en alguna de las evidencias exigidas.

La prueba positiva confirma la posibilidad de desplegar una imagen con las tres evidencias verificadas, mientras que los escenarios negativos demuestran el rechazo cuando falta uno de los mecanismos de confianza evaluados.

En particular, N2 y N3 permiten comprobar que la presencia de una firma válida no es suficiente para superar el proceso de admisión cuando las atestaciones adicionales son obligatorias.

## 7. Trazabilidad e integridad de las evidencias

Las evidencias generadas durante esta fase se almacenan en:

`docs/evidencias/fase-08/`

Se han conservado diferentes tipos de información:

- Registros de diagnóstico y preparación del entorno.
- Evidencias de instalación y configuración de Sigstore Policy Controller.
- Manifiestos Kubernetes utilizados en los escenarios de prueba.
- Resultados de verificación de firmas y atestaciones.
- Salidas de los webhooks de admisión.
- Documentos JSON de verificación.
- Capturas de pantalla de los resultados experimentales.
- Ficheros de comprobación de integridad SHA-256.

### 7.1. Relación entre escenarios y evidencias

| Escenario | Evidencias principales |
|---|---|
| Preparación y configuración | `00-preflight-diagnostico.txt`, `02-policy-controller-installed.txt`, `04-policy-preflight.txt` |
| Admisión positiva | `05-positive-admission-rerun.txt`, `22-positive-cosign-verification.txt`, `23-positive-slsa-verification.json`, `24-positive-sbom-verification.json` |
| N1: ausencia de firma | `07-cosign-no-signature.txt`, `08-negative-admission-no-signature.txt` |
| N2: ausencia de SLSA | `11-n2-cosign-verification.txt`, `12-n2-sbom-verification-oci.json`, `12-n2-sbom-verification-github.json`, `13-n2-negative-no-slsa.txt` |
| N3: ausencia de SBOM | `17-n3-cosign-verification.txt`, `18-n3-slsa-verification.json`, `20-n3-negative-admission.txt` |

### 7.2. Comprobación de integridad SHA-256

Se generaron manifiestos de integridad específicos para los escenarios N2, N3 y positivo.

Los archivos utilizados son:

- `14-n2-evidence-sha256.txt`
- `21-n3-evidence-sha256.txt`
- `26-positive-admission-evidence-sha256.txt`

La comprobación se realizó mediante `sha256sum -c`.

Los resultados obtenidos confirmaron:

| Conjunto de evidencias | Archivos comprobados | Resultado |
|---|---:|---|
| N2 | 8 | Correcto |
| N3 | 5 | Correcto |
| Escenario positivo | 8 | Correcto |

La comprobación confirmó que todos los archivos incluidos en los tres manifiestos conservaban los hashes SHA-256 registrados.

Debe señalarse que los manifiestos SHA-256 proporcionan un mecanismo
de comprobación de integridad respecto a los valores registrados,
permitiendo detectar modificaciones posteriores en los archivos de
evidencia. No obstante, al almacenarse tanto los archivos como sus
respectivos manifiestos dentro del mismo repositorio, este mecanismo
no constituye por sí solo una garantía independiente frente a
modificaciones coordinadas de ambos elementos. Para reforzar esta
garantía en un entorno productivo, podría complementarse con
mecanismos adicionales, como la firma de commits, el almacenamiento
inmutable de evidencias o la conservación externa de los manifiestos
de integridad.


Este procedimiento permite detectar modificaciones posteriores en los archivos de evidencia y facilita la trazabilidad de los resultados documentados.

## 8. Limitaciones y consideraciones

Los resultados obtenidos deben interpretarse dentro del alcance experimental de esta implementación.

En primer lugar, la verificación satisfactoria de una provenance con predicado SLSA demuestra la autenticidad y correspondencia de la atestación examinada, pero no acredita por sí sola el cumplimiento integral de SLSA Build Level 3.

La evaluación global de dicho nivel requiere analizar adicionalmente las garantías del proceso de construcción y de la plataforma que genera la provenance, conforme a los requisitos de la versión de SLSA utilizada como referencia.

En segundo lugar, la existencia de un SBOM CycloneDX no implica que los componentes identificados estén libres de vulnerabilidades. El SBOM proporciona información sobre la composición del artefacto, pero su análisis frente a bases de datos de vulnerabilidades constituye una actividad adicional.

Asimismo, una firma criptográfica válida permite comprobar la integridad del artefacto y la identidad asociada a su firma, pero no garantiza por sí misma que el contenido de la imagen sea seguro.

Otra consideración importante es que las políticas implementadas verifican la existencia y validez de las evidencias configuradas, pero no sustituyen un proceso integral de evaluación de riesgos, análisis de vulnerabilidades y revisión de las dependencias del software.

Finalmente, la validación se ha realizado en un entorno local basado en kind. Por ello, los resultados demuestran el funcionamiento de los controles en el escenario experimental, sin constituir una evaluación de su comportamiento bajo todas las condiciones operativas de un clúster de producción.

## 9. Conclusiones de la fase

La octava fase ha permitido implementar y evaluar un mecanismo de control de admisión basado en evidencias criptográficas y metadatos verificables de la cadena de suministro de software.

La integración de Sigstore Policy Controller con las políticas definidas permitió comprobar que Kubernetes puede condicionar la admisión de imágenes a la existencia de una firma válida, una provenance SLSA y una atestación SBOM CycloneDX.

Los resultados experimentales fueron satisfactorios en los cuatro escenarios evaluados:

- La imagen que disponía de las tres evidencias pudo desplegarse correctamente.
- La imagen sin firma válida fue rechazada.
- La imagen sin provenance SLSA fue rechazada, a pesar de disponer de firma y SBOM válidas.
- La imagen sin atestación SBOM fue rechazada, a pesar de disponer de firma y provenance SLSA válidas.

De este modo, se demuestra la viabilidad de incorporar controles de confianza en el punto de despliegue, complementando los mecanismos de generación y verificación de evidencias implementados en las fases anteriores.

La fase proporciona, por tanto, una validación experimental del flujo de confianza desde la construcción de la imagen hasta su admisión en Kubernetes, reforzando la trazabilidad e integridad de los artefactos que forman parte de la cadena de suministro de software.
