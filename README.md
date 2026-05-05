# Balance Site

Site estático da plataforma Balance (Linedata), servido via nginx e hospedado em Kubernetes na Magalu Cloud.

## Arquitetura

```
GitHub (push master)
        │
        ▼
GitHub Actions
  ├── docker build + push → Registry Magalu (container-registry.br-se1.magalu.cloud)
  └── kubectl set image   → Cluster K8s (Rancher)
                                  │
                              Namespace: dev
                              Deployment: balance-site
                              Service: balance-site (ClusterIP :80)
                              Ingress: Traefik → balance.ia.br
                              TLS: Let's Encrypt (cert-manager)
```

## Rodar localmente

```bash
# Build da imagem
docker build -t balance-site:local .

# Subir o container na porta 8080
docker run --rm -p 8080:80 balance-site:local
```

Acesse em: http://localhost:8080

## Deploy

Qualquer push na branch `master` dispara o pipeline automaticamente:

1. Build da imagem Docker com tag `:<sha-curto>` e `:latest`
2. Push para o registry da Magalu Cloud
3. `kubectl set image` no Deployment existente
4. Aguarda rollout com timeout de 5 minutos

Também é possível disparar manualmente pela aba **Actions → Run workflow** no GitHub.

## Rollback

**Via kubectl:**
```bash
kubectl rollout undo deployment/balance-site -n dev

# Ou para uma revisão específica:
kubectl rollout history deployment/balance-site -n dev
kubectl rollout undo deployment/balance-site -n dev --to-revision=<N>
```

**Via Rancher:** Workloads → balance-site → Redeploy / selecionar revisão anterior.

## Secrets necessários no GitHub

Configure em **Settings → Secrets and variables → Actions**:

| Secret               | Descrição                                      |
|---------------------|------------------------------------------------|
| `REGISTRY_USER`      | Usuário do registry Magalu Cloud             |
| `REGISTRY_PASSWORD`  | Senha do registry Magalu Cloud               |
| `KUBECONFIG`         | kubeconfig do cluster, codificado em base64  |

### Como obter cada secret

**Credenciais do registry:**
```bash
mgc container-registry credentials get
# Copie os campos username e password
```

**kubeconfig em base64:**
```bash
cat ~/.kube/k8s-linedata.yaml | base64 -w 0
# Cole o output inteiro como valor do secret KUBECONFIG_DATA
```
