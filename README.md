# CNCF Plan de estudio

Este repositorio es **solo un plan de estudio**: un índice ordenado de algunos temas del ecosistema CNCF. Aquí no está el laboratorio completo de cada bloque; el trabajo práctico conviene hacerlo en **repositorios dedicados**, uno por tema (o por unidad del plan). Las tablas indican el **Reositorio** y su enfoque.

## Setup

Comprueba que las herramientas de línea de comandos necesarias para seguir el laboratorio (p. ej. Istio básico con Kind) estén instaladas y en el `PATH`: **Docker**, **curl**, **Kind**, **kubectl**, **tfenv**, **istioctl**, **watch**, **hey** y **k9s**.

**Cómo ejecutarlo:**

```sh
chmod +x ./scripts/setup && ./scripts/setup
```

Si todo está bien, verás **No issues found!**. Si algo falla, el script indica cuántas categorías tienen problemas y, en macOS, imprime una línea sugerida **`brew install …`** con **solo** los paquetes Homebrew que correspondan a binarios ausentes; ejecútala, instala lo que falte (para Docker en Mac a veces conviene `brew install --cask docker` en lugar del paquete `docker` del hint), y vuelve a lanzar **`./scripts/setup`** hasta que quede limpio.

---

## Kubernetes (raw)

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-kubernetes-01-cluster-y-kubectl` | Contextos, namespaces, `kubectl` esencial, objetos básicos |
| `cncf-kubernetes-02-pods-deployments` | Pods, ReplicaSet, Deployment, rolling updates, `kubectl rollout` |
| `cncf-kubernetes-03-services-y-dns` | Service (ClusterIP/NodePort/LoadBalancer), DNS del cluster, Endpoints |
| `cncf-kubernetes-04-config-y-secrets` | ConfigMap, Secret, montaje en volúmenes/env, buenas prácticas |
| `cncf-kubernetes-05-recursos-y-probes` | requests/limits, QoS, liveness/readiness/startup probes |
| `cncf-kubernetes-06-storage` | PV, PVC, StorageClass, volúmenes efímeros vs persistentes |
| `cncf-kubernetes-07-jobs-cronjobs-statefulsets` | Job, CronJob, StatefulSet (identidad estable, headless) |
| `cncf-kubernetes-08-rbac` | Roles, ClusterRoles, bindings, service accounts, mínimo privilegio |
| `cncf-kubernetes-09-networkpolicy` | Políticas de red (cuando el CNI lo soporta), aislamiento por namespace |
| `cncf-kubernetes-10-ingress-basico` | Ingress clásico (puente hacia Gateway API en otra guía) |

---

## Helm

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-helm-01-instalacion-y-comandos` | `helm install/upgrade/rollback`, releases, historial |
| `cncf-helm-02-chart-anatomia` | Chart.yaml, values, templates, `helm template` |
| `cncf-helm-03-values-y-entornos` | `-f`, overrides, patrones dev/stage/prod |
| `cncf-helm-04-dependencies-y-subcharts` | `Chart.yaml` dependencies, condiciones |
| `cncf-helm-05-hooks-y-tests` | Hooks pre/post, `helm test` |
| `cncf-helm-06-oci-y-repositorios` | Charts en OCI, firmas/provenance (nivel práctico) |

---

## Keycloak

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-keycloak-01-conceptos-y-arquitectura` | OIDC/OAuth2, realms, clients, roles, flujos de autenticación |
| `cncf-keycloak-02-instalacion-k8s` | Helm/operator, perfiles, health checks, addons básicos |
| `cncf-keycloak-03-realms-usuarios-clients` | Realm, usuarios/grupos, clients confidenciales vs públicos |
| `cncf-keycloak-04-seguridad-aplicaciones-oidc` | Integrar apps web/API con OIDC (redirect URIs, scopes, PKCE) |
| `cncf-keycloak-05-tokens-y-sessions` | JWT, refresh tokens, revocación, gestión de sesiones |
| `cncf-keycloak-06-identity-broker-y-federacion` | IdP externo (Google, LDAP, SAML) como identity broker |
| `cncf-keycloak-07-authorization-services` | Recursos, scopes, políticas y permisos (UMA a alto nivel) |
| `cncf-keycloak-08-temas-y-operacion` | Themes, export/import, backup, troubleshooting y HA (intro) |

---

## Gateway API

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-gatewayapi-01-conceptos-y-crds` | GatewayClass, Gateway, HTTPRoute, roles (infra vs app) |
| `cncf-gatewayapi-02-http-routing` | Matches, filtros básicos, backends tipo Service |
| `cncf-gatewayapi-03-tls-y-listeners` | Listeners HTTPS, certificados, hostnames |
| `cncf-gatewayapi-04-cross-namespace` | `ReferenceGrant`, rutas en namespace distinto al Gateway |
| `cncf-gatewayapi-05-migracion-desde-ingress` | Estrategia, `ingress2gateway`, pruebas en paralelo |
| `cncf-gatewayapi-06-conformance-y-eleccion` | Tablas de conformidad, limitaciones por implementación |

---

## Istio

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-istio-01-instalacion-y-perfiles` | `istioctl`/Helm, perfiles, addons opcionales, verificación del mesh |
| `cncf-istio-02-sidecar-injection` | Namespace labels, revisiones, troubleshooting de sidecars |
| `cncf-istio-03-traffic-management` | VirtualService, DestinationRule, subsets, retries, timeouts |
| `cncf-istio-04-observabilidad` | Métricas, trazas, acceso a Kiali/Jaeger (según instalación) |
| `cncf-istio-05-mtls-y-politicas` | STRICT vs PERMISSIVE, PeerAuthentication, políticas por workload |
| `cncf-istio-06-authorization` | AuthorizationPolicy (JWT, claims, paths), deny/allow |
| `cncf-istio-07-gateway-api-con-istio` | Gateway API como front door con Istio (GatewayClass, HTTPRoute) |
| `cncf-istio-08-ambient-mode` | Ambient: ztunnel, waypoints, diferencias vs sidecar, cuándo usarlo |
| `cncf-istio-09-tls-certificados` | SDS, cert-manager, dominios/SNI, terminación y origen TLS |
| `cncf-istio-10-multicluster-resumen` | East-west / multi-primary (introducción; avanzado como guía aparte) |

---

## Kong

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-kong-01-arquitectura-y-modos` | DB-less vs con DB, hybrid/traditional (visión general) |
| `cncf-kong-02-instalacion-helm-k8s` | Helm chart, Service/Deployment, exponer el proxy |
| `cncf-kong-03-rutas-y-servicios` | Route, Service (upstream), consumers básicos |
| `cncf-kong-04-plugins-esenciales` | Rate limiting, auth (key-auth/JWT según caso), logging |
| `cncf-kong-05-ingress-controller` | Kong como Ingress/Gateway con CRDs (según producto) |
| `cncf-kong-06-tls-y-admin-api` | Certificados del proxy, endurecer Admin API / RBAC |

---

## Spring Cloud Gateway

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-springcloudgateway-01-conceptos-y-arquitectura` | Gateway reactivo (WebFlux), rutas, filtros, encaje en Spring Cloud |
| `cncf-springcloudgateway-02-proyecto-y-rutas-basicas` | Spring Boot, dependencias, `RouteLocator`, predicates y URIs |
| `cncf-springcloudgateway-03-load-balancing-y-discovery` | `lb://`, integración con Eureka/Consul/K8s Service (según caso) |
| `cncf-springcloudgateway-04-filtros-globales-y-custom` | Filtros built-in, orden de ejecución, filtros propios (GatewayFilter) |
| `cncf-springcloudgateway-05-seguridad-oauth2-oidc` | Resource Server, JWT con Keycloak/OIDC, rutas públicas vs protegidas |
| `cncf-springcloudgateway-06-resiliencia-y-limites` | Circuit breaker, retries, timeouts, rate limiting (Resilience4j) |
| `cncf-springcloudgateway-07-observabilidad` | Actuator, Micrometer, métricas, trazas distribuidas (OpenTelemetry) |
| `cncf-springcloudgateway-08-kubernetes-y-gitops` | Imagen, Deployment/Service, health probes, despliegue con Argo CD |

---

## Argo CD

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-argocd-01-instalacion-y-ui` | Instalación, proyectos, primera app |
| `cncf-argocd-02-sync-policies` | automated sync, prune, selfHeal, sync waves |
| `cncf-argocd-03-fuentes-helm-kustomize` | App desde Helm chart, Kustomize, directorios |
| `cncf-argocd-04-health-y-hooks` | Custom health, hooks de Helm vs Argo |
| `cncf-argocd-05-rbac-argocd` | Políticas en Argo CD, proyectos y restricciones |
| `cncf-argocd-06-secret-management` | Patrones con Sealed Secrets / External Secrets / SOPS |
| `cncf-argocd-07-patterns-app-of-apps` | App of Apps, bootstrap del cluster |

---

## Kyverno

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-kyverno-01-conceptos-y-instalacion` | Admission vs background, CRDs, instalación con Helm |
| `cncf-kyverno-02-validate-policies` | Reglas de validación, `validationFailureAction` (Enforce/Audit) |
| `cncf-kyverno-03-mutate-policies` | Mutación en admission, patches JSON, defaults en recursos |
| `cncf-kyverno-04-generate-policies` | Generar ConfigMaps, NetworkPolicies u otros recursos derivados |
| `cncf-kyverno-05-image-verification` | Políticas de imágenes (digest, registries, cosign/Sigstore) |
| `cncf-kyverno-06-exceptions-y-reporting` | PolicyExceptions, PolicyReports, visibilidad de incumplimientos |
| `cncf-kyverno-07-patrones-gitops-y-argocd` | Orden de apply, sync waves, encaje con Argo CD y CI |

---

## Karpenter

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-karpenter-01-conceptos` | Cómo encaja con el scheduler, nodos bajo demanda |
| `cncf-karpenter-02-nodepools` | NodePool: requirements, limits, labels, taints |
| `cncf-karpenter-03-scheduling-workloads` | requests, affinity, topology spread, relación con lo que pide Karpenter |
| `cncf-karpenter-04-consolidacion-y-expiry` | Consolidación, expiración de nodos, ahorro de coste |
| `cncf-karpenter-05-interrupciones` | Spot/interrupciones, PDBs, comportamiento esperado |

---

## Crossplane

| Repositorio | Enfoque |
|------------------|---------|
| `cncf-crossplane-01-instalacion-y-providers` | Instalar Crossplane, instalar un provider, primer MR |
| `cncf-crossplane-02-composite-resources` | XRD, Composition, Claims, flujo “API de plataforma” |
| `cncf-crossplane-03-composition-patrones` | Patches, transforms, composición por capas |
| `cncf-crossplane-04-functions` | Composition Functions (Go/Python) a alto nivel |
| `cncf-crossplane-05-gitops-con-argocd` | Orden de apply, health, drift (encaje con Argo CD) |
| `cncf-crossplane-06-import-y-day2` | Import de recursos existentes, upgrades, troubleshooting |

---

## Notas de convención

- Un solo identificador de tópico por carpeta: `kubernetes`, `helm`, `keycloak`, `gatewayapi`, `istio`, `kong`, `springcloudgateway`, `argocd`, `kyverno`, `karpenter`, `crossplane`.
- Evita versiones en el nombre de la carpeta; documenta Istio/Kong/Helm/etc. dentro del README de cada guía.
- Referencias útiles: [Istio](https://istio.io/latest/docs/), [Gateway API](https://gateway-api.sigs.k8s.io/), [Kong Gateway](https://developer.konghq.com/index/gateway/), [Spring Cloud Gateway](https://docs.spring.io/spring-cloud-gateway/reference/), [Helm](https://helm.sh/docs/), [Argo CD](https://argo-cd.readthedocs.io/), [Karpenter](https://karpenter.sh/docs/), [Crossplane](https://docs.crossplane.io/latest/), [Keycloak](https://www.keycloak.org/documentation), [Kyverno](https://kyverno.io/docs/).
