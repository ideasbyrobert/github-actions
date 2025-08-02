# Container Orchestration Pipelines: Real-World Scenarios

## The Core Truth
Modern applications don't just run in containers - they live in orchestrated ecosystems. GitHub Actions bridges your code to Kubernetes, ArgoCD, Rancher, and beyond. Here's how the pros do it.

## Scenario 1: GitOps with ArgoCD

### The Setup
Your application deploys to Kubernetes via ArgoCD. GitHub Actions builds, tests, and updates manifests. ArgoCD handles the actual deployment.

```yaml
name: GitOps Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
  ARGOCD_SERVER: argocd.example.com
  MANIFEST_REPO: myorg/k8s-manifests

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
      image-digest: ${{ steps.build.outputs.digest }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        
      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
          
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=sha,prefix={{branch}}-
            type=raw,value={{branch}}-{{date 'YYYYMMDD-HHmmss'}}
            
      - name: Build and push image
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          
  update-manifests:
    needs: build-and-push
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout manifest repo
        uses: actions/checkout@v4
        with:
          repository: ${{ env.MANIFEST_REPO }}
          token: ${{ secrets.MANIFEST_REPO_TOKEN }}
          
      - name: Update image tag
        run: |
          # Determine environment
          if [[ "${{ github.ref }}" == "refs/heads/main" ]]; then
            ENV_DIR="production"
          else
            ENV_DIR="staging"
          fi
          
          # Update kustomization.yaml
          cd overlays/$ENV_DIR
          kustomize edit set image app=${{ needs.build-and-push.outputs.image-tag }}
          
          # Update with digest for immutability
          IMAGE_WITH_DIGEST="${{ needs.build-and-push.outputs.image-tag }}@${{ needs.build-and-push.outputs.image-digest }}"
          sed -i "s|newTag:.*|newTag: ${IMAGE_WITH_DIGEST##*:}|" kustomization.yaml
          
      - name: Commit and push
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "Update image to ${{ needs.build-and-push.outputs.image-tag }}"
          git push
          
  sync-argocd:
    needs: update-manifests
    runs-on: ubuntu-latest
    
    steps:
      - name: Sync ArgoCD Application
        run: |
          # Install ArgoCD CLI
          curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
          chmod +x /usr/local/bin/argocd
          
          # Login to ArgoCD
          argocd login ${{ env.ARGOCD_SERVER }} \
            --username admin \
            --password ${{ secrets.ARGOCD_PASSWORD }} \
            --insecure
            
          # Determine app name
          APP_NAME=$([ "${{ github.ref }}" == "refs/heads/main" ] && echo "myapp-prod" || echo "myapp-staging")
          
          # Sync application
          argocd app sync $APP_NAME --force
          argocd app wait $APP_NAME --health
```

### ArgoCD Application Manifest
```yaml
# argocd-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: main
    path: overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

## Scenario 2: Multi-Cloud Kubernetes with Rancher

### The Pipeline
Deploy to multiple Kubernetes clusters across AWS, Azure, and GCP, all managed by Rancher.

```yaml
name: Multi-Cloud Deployment
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      target_clusters:
        description: 'Target clusters (comma-separated)'
        required: false
        default: 'aws-prod,azure-prod,gcp-prod'

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.image.outputs.image }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build multi-arch image
        id: image
        run: |
          # Build for multiple architectures
          docker buildx create --use
          docker buildx build \
            --platform linux/amd64,linux/arm64 \
            --tag myregistry.io/myapp:${{ github.sha }} \
            --push .
            
          echo "image=myregistry.io/myapp:${{ github.sha }}" >> $GITHUB_OUTPUT
          
  deploy-via-rancher:
    needs: build
    runs-on: ubuntu-latest
    strategy:
      matrix:
        cluster: ${{ fromJSON(format('[{0}]', inputs.target_clusters || '"aws-prod","azure-prod","gcp-prod"')) }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Rancher CLI
        run: |
          wget https://github.com/rancher/cli/releases/download/v2.7.0/rancher-linux-amd64-v2.7.0.tar.gz
          tar -xzf rancher-linux-amd64-v2.7.0.tar.gz
          sudo mv rancher-v2.7.0/rancher /usr/local/bin/
          
      - name: Login to Rancher
        run: |
          rancher login ${{ secrets.RANCHER_URL }} \
            --token ${{ secrets.RANCHER_TOKEN }} \
            --skip-verify
            
      - name: Deploy to cluster
        run: |
          # Switch context to target cluster
          rancher context switch ${{ matrix.cluster }}
          
          # Apply Kubernetes manifests
          kubectl apply -f k8s/namespace.yaml
          
          # Use Helm to deploy
          helm upgrade --install myapp ./helm/myapp \
            --namespace production \
            --set image.repository=myregistry.io/myapp \
            --set image.tag=${{ github.sha }} \
            --set cluster.name=${{ matrix.cluster }} \
            --set cluster.region=$(rancher cluster ls | grep ${{ matrix.cluster }} | awk '{print $4}') \
            --wait
            
      - name: Verify deployment
        run: |
          kubectl rollout status deployment/myapp -n production
          kubectl get pods -n production -l app=myapp
          
      - name: Run smoke tests
        run: |
          # Get the appropriate endpoint for each cloud
          case "${{ matrix.cluster }}" in
            aws-prod)
              ENDPOINT=$(kubectl get svc myapp -n production -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
              ;;
            azure-prod|gcp-prod)
              ENDPOINT=$(kubectl get svc myapp -n production -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
              ;;
          esac
          
          # Run health checks
          for i in {1..30}; do
            if curl -f http://$ENDPOINT/health; then
              echo "Health check passed"
              break
            fi
            sleep 10
          done
```

## Scenario 3: On-Premises Kubernetes with Self-Hosted Runners

### The Challenge
Deploy to on-premises Kubernetes clusters that can't be accessed from GitHub's cloud runners.

```yaml
name: On-Premises Deployment
on:
  push:
    branches: [main]
    
jobs:
  build-and-push-to-registry:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build and push to private registry
        run: |
          # Build image
          docker build -t ${{ secrets.PRIVATE_REGISTRY }}/myapp:${{ github.sha }} .
          
          # Login to private registry accessible from both cloud and on-prem
          echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login ${{ secrets.PRIVATE_REGISTRY }} \
            --username ${{ secrets.REGISTRY_USERNAME }} --password-stdin
            
          # Push image
          docker push ${{ secrets.PRIVATE_REGISTRY }}/myapp:${{ github.sha }}
          
      - name: Trigger on-premises deployment
        run: |
          # Send deployment request to on-premises webhook
          curl -X POST ${{ secrets.ONPREM_WEBHOOK_URL }} \
            -H "Authorization: Bearer ${{ secrets.ONPREM_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{
              "image": "${{ secrets.PRIVATE_REGISTRY }}/myapp:${{ github.sha }}",
              "commit": "${{ github.sha }}",
              "author": "${{ github.actor }}",
              "message": "${{ github.event.head_commit.message }}"
            }'
            
  deploy-on-premises:
    needs: build-and-push-to-registry
    runs-on: [self-hosted, on-premises, kubernetes]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to on-premises cluster
        run: |
          # We're now running on a self-hosted runner inside the network
          kubectl config use-context on-premises-prod
          
          # Update deployment
          kubectl set image deployment/myapp \
            myapp=${{ secrets.PRIVATE_REGISTRY }}/myapp:${{ github.sha }} \
            -n production
            
          # Wait for rollout
          kubectl rollout status deployment/myapp -n production
          
      - name: Update on-premises GitLab
        run: |
          # Many on-prem setups use GitLab for internal tracking
          curl -X POST https://gitlab.internal.company.com/api/v4/projects/${{ secrets.GITLAB_PROJECT_ID }}/statuses/${{ github.sha }} \
            -H "PRIVATE-TOKEN: ${{ secrets.GITLAB_TOKEN }}" \
            -d "state=success" \
            -d "description=Deployed to production" \
            -d "target_url=${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

### Self-Hosted Runner Configuration
```yaml
# runner-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: github-runner
  namespace: github-runners
spec:
  replicas: 3
  selector:
    matchLabels:
      app: github-runner
  template:
    metadata:
      labels:
        app: github-runner
    spec:
      serviceAccountName: github-runner
      containers:
      - name: runner
        image: myregistry/github-runner:latest
        env:
        - name: GITHUB_TOKEN
          valueFrom:
            secretKeyRef:
              name: github-runner-token
              key: token
        - name: GITHUB_OWNER
          value: "myorg"
        - name: GITHUB_REPOSITORY
          value: "myapp"
        - name: RUNNER_LABELS
          value: "self-hosted,on-premises,kubernetes"
        volumeMounts:
        - name: docker-sock
          mountPath: /var/run/docker.sock
      volumes:
      - name: docker-sock
        hostPath:
          path: /var/run/docker.sock
```

## Scenario 4: Blue-Green Deployment with Istio

### Advanced Traffic Management
Use Istio for sophisticated blue-green deployments with gradual traffic shifting.

```yaml
name: Blue-Green with Istio
on:
  push:
    branches: [main]

jobs:
  deploy-green:
    runs-on: ubuntu-latest
    outputs:
      green-version: ${{ steps.version.outputs.version }}
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Generate version
        id: version
        run: echo "version=${{ github.sha }}" >> $GITHUB_OUTPUT
        
      - name: Build and push green version
        run: |
          docker build -t myregistry/myapp:${{ steps.version.outputs.version }} .
          docker push myregistry/myapp:${{ steps.version.outputs.version }}
          
      - name: Deploy green version
        run: |
          # Deploy new version as "green"
          helm upgrade --install myapp-green ./helm/myapp \
            --namespace production \
            --set version=green \
            --set image.tag=${{ steps.version.outputs.version }} \
            --set replicaCount=3 \
            --wait
            
      - name: Configure Istio for testing
        run: |
          # Route test traffic to green
          cat <<EOF | kubectl apply -f -
          apiVersion: networking.istio.io/v1beta1
          kind: VirtualService
          metadata:
            name: myapp
            namespace: production
          spec:
            hosts:
            - myapp.example.com
            http:
            - match:
              - headers:
                  x-version:
                    exact: green
              route:
              - destination:
                  host: myapp-green
                  port:
                    number: 80
            - route:
              - destination:
                  host: myapp-blue
                  port:
                    number: 80
          EOF
          
  test-green:
    needs: deploy-green
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run integration tests
        run: |
          # Test green version
          npm run test:integration -- \
            --baseUrl https://myapp.example.com \
            --header "x-version: green"
            
      - name: Run performance tests
        run: |
          # Load test green version
          k6 run \
            --env BASE_URL=https://myapp.example.com \
            --env VERSION_HEADER="x-version: green" \
            performance-tests/load-test.js
            
  gradual-rollout:
    needs: test-green
    runs-on: ubuntu-latest
    
    steps:
      - name: Shift traffic gradually
        run: |
          # Shift traffic in stages
          for PERCENT in 10 25 50 75 100; do
            echo "Shifting ${PERCENT}% traffic to green"
            
            cat <<EOF | kubectl apply -f -
            apiVersion: networking.istio.io/v1beta1
            kind: VirtualService
            metadata:
              name: myapp
              namespace: production
            spec:
              hosts:
              - myapp.example.com
              http:
              - route:
                - destination:
                    host: myapp-green
                    port:
                      number: 80
                  weight: $PERCENT
                - destination:
                    host: myapp-blue
                    port:
                      number: 80
                  weight: $((100 - PERCENT))
          EOF
            
            # Monitor for 5 minutes
            sleep 300
            
            # Check error rates
            ERROR_RATE=$(kubectl exec -n istio-system deployment/prometheus -- \
              promtool query instant \
              'sum(rate(istio_request_total{destination_service="myapp-green",response_code=~"5.."}[5m])) / sum(rate(istio_request_total{destination_service="myapp-green"}[5m]))' | \
              grep -oP 'value: \K[0-9.]+')
              
            if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
              echo "Error rate too high: $ERROR_RATE"
              exit 1
            fi
          done
          
      - name: Promote green to blue
        run: |
          # Update blue deployment
          kubectl set image deployment/myapp-blue \
            myapp=myregistry/myapp:${{ needs.deploy-green.outputs.green-version }} \
            -n production
            
          # Wait for rollout
          kubectl rollout status deployment/myapp-blue -n production
          
          # Remove green deployment
          helm uninstall myapp-green -n production
```

## Scenario 5: Hybrid Cloud with AWS EKS and On-Premises

### The Architecture
Deploy to both AWS EKS and on-premises Kubernetes, with data synchronization.

```yaml
name: Hybrid Cloud Deployment
on:
  push:
    branches: [main]
    
env:
  AWS_REGION: us-east-1
  EKS_CLUSTER: production-cluster

jobs:
  build-universal-image:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.build.outputs.image }}
      
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image for both environments
        id: build
        run: |
          # Build with both cloud and on-prem configurations
          docker buildx build \
            --platform linux/amd64,linux/arm64 \
            --build-arg CLOUD_ENABLED=true \
            --build-arg ONPREM_ENABLED=true \
            --tag myregistry/myapp:${{ github.sha }} \
            --push .
            
          echo "image=myregistry/myapp:${{ github.sha }}" >> $GITHUB_OUTPUT
          
  deploy-to-eks:
    needs: build-universal-image
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
          
      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig \
            --region ${{ env.AWS_REGION }} \
            --name ${{ env.EKS_CLUSTER }}
            
      - name: Deploy to EKS
        run: |
          # Create cloud-specific configmap
          kubectl create configmap cloud-config \
            --from-literal=environment=aws \
            --from-literal=region=${{ env.AWS_REGION }} \
            --from-literal=s3_bucket=${{ secrets.S3_BUCKET }} \
            --dry-run=client -o yaml | kubectl apply -f -
            
          # Deploy application
          helm upgrade --install myapp ./helm/myapp \
            --namespace production \
            --set image.repository=myregistry/myapp \
            --set image.tag=${{ github.sha }} \
            --set cloudProvider=aws \
            --set persistence.storageClass=gp3 \
            --set ingress.annotations."kubernetes\.io/ingress\.class"=alb \
            --wait
            
  deploy-to-onprem:
    needs: build-universal-image
    runs-on: [self-hosted, on-premises]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to on-premises cluster
        run: |
          # Use local cluster context
          kubectl config use-context onprem-production
          
          # Create on-prem specific configmap
          kubectl create configmap onprem-config \
            --from-literal=environment=onprem \
            --from-literal=datacenter=primary \
            --from-literal=nfs_server=${{ secrets.NFS_SERVER }} \
            --dry-run=client -o yaml | kubectl apply -f -
            
          # Deploy with on-prem specific values
          helm upgrade --install myapp ./helm/myapp \
            --namespace production \
            --set image.repository=myregistry/myapp \
            --set image.tag=${{ github.sha }} \
            --set cloudProvider=onprem \
            --set persistence.storageClass=nfs-client \
            --set nodeSelector.location=datacenter \
            --wait
            
  setup-data-sync:
    needs: [deploy-to-eks, deploy-to-onprem]
    runs-on: ubuntu-latest
    
    steps:
      - name: Configure bi-directional sync
        run: |
          # Setup Kafka MirrorMaker 2 for data sync
          kubectl apply -f - <<EOF
          apiVersion: kafka.strimzi.io/v1beta2
          kind: KafkaMirrorMaker2
          metadata:
            name: hybrid-cloud-sync
            namespace: kafka
          spec:
            version: 3.3.1
            replicas: 3
            connectCluster: "hybrid-connect"
            clusters:
            - alias: "aws"
              bootstrapServers: ${{ secrets.AWS_KAFKA_BROKERS }}
              tls:
                trustedCertificates:
                - secretName: aws-cluster-ca-cert
                  certificate: ca.crt
            - alias: "onprem"
              bootstrapServers: ${{ secrets.ONPREM_KAFKA_BROKERS }}
              tls:
                trustedCertificates:
                - secretName: onprem-cluster-ca-cert
                  certificate: ca.crt
            mirrors:
            - sourceCluster: "aws"
              targetCluster: "onprem"
              sourceConnector:
                config:
                  replication.factor: 3
                  offset-syncs.topic.replication.factor: 3
              checkpoint:
                enabled: true
              topicsPattern: "production.*"
            - sourceCluster: "onprem"
              targetCluster: "aws"
              sourceConnector:
                config:
                  replication.factor: 3
                  offset-syncs.topic.replication.factor: 3
              checkpoint:
                enabled: true
              topicsPattern: "production.*"
          EOF
```

## Scenario 6: Disaster Recovery with Multi-Region

### Active-Active Multi-Region Setup
Deploy to multiple regions with automatic failover capabilities.

```yaml
name: Multi-Region DR Deployment
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      primary_region:
        description: 'Primary region'
        default: 'us-east-1'
        type: choice
        options:
          - us-east-1
          - eu-west-1
          - ap-southeast-1

jobs:
  deploy-multi-region:
    strategy:
      matrix:
        region: [us-east-1, eu-west-1, ap-southeast-1]
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure kubectl for region
        run: |
          # Configure access to regional cluster
          if [[ "${{ matrix.region }}" == "us-east-1" ]]; then
            CLUSTER_ENDPOINT=${{ secrets.US_EAST_CLUSTER }}
            CLUSTER_CA=${{ secrets.US_EAST_CA }}
          elif [[ "${{ matrix.region }}" == "eu-west-1" ]]; then
            CLUSTER_ENDPOINT=${{ secrets.EU_WEST_CLUSTER }}
            CLUSTER_CA=${{ secrets.EU_WEST_CA }}
          else
            CLUSTER_ENDPOINT=${{ secrets.AP_SOUTHEAST_CLUSTER }}
            CLUSTER_CA=${{ secrets.AP_SOUTHEAST_CA }}
          fi
          
          # Setup kubeconfig
          kubectl config set-cluster k8s-${{ matrix.region }} \
            --server=$CLUSTER_ENDPOINT \
            --certificate-authority=<(echo "$CLUSTER_CA" | base64 -d)
            
      - name: Deploy to region
        run: |
          # Determine if this is primary region
          IS_PRIMARY=$([[ "${{ matrix.region }}" == "${{ inputs.primary_region || 'us-east-1' }}" ]] && echo "true" || echo "false")
          
          # Deploy with region-specific configuration
          helm upgrade --install myapp ./helm/myapp \
            --namespace production \
            --set global.region=${{ matrix.region }} \
            --set global.isPrimary=$IS_PRIMARY \
            --set image.tag=${{ github.sha }} \
            --set database.endpoint=${{ secrets[format('{0}_DB_ENDPOINT', matrix.region)] }} \
            --set cdn.enabled=true \
            --set cdn.provider=cloudfront \
            --set replicaCount=$([[ "$IS_PRIMARY" == "true" ]] && echo "5" || echo "3") \
            --wait
            
      - name: Configure cross-region networking
        run: |
          # Setup VPC peering or transit gateway routes
          kubectl apply -f - <<EOF
          apiVersion: networking.k8s.io/v1
          kind: NetworkPolicy
          metadata:
            name: allow-cross-region
            namespace: production
          spec:
            podSelector: {}
            policyTypes:
            - Ingress
            - Egress
            ingress:
            - from:
              - namespaceSelector:
                  matchLabels:
                    name: production
            egress:
            - to:
              - namespaceSelector:
                  matchLabels:
                    name: production
            - ports:
              - port: 443
                protocol: TCP
              - port: 5432
                protocol: TCP
          EOF
          
  configure-global-load-balancer:
    needs: deploy-multi-region
    runs-on: ubuntu-latest
    
    steps:
      - name: Update Route53 with health checks
        run: |
          # Create health checks for each region
          for REGION in us-east-1 eu-west-1 ap-southeast-1; do
            HEALTH_CHECK_ID=$(aws route53 create-health-check \
              --caller-reference "myapp-$REGION-${{ github.sha }}" \
              --health-check-config '{
                "Type": "HTTPS",
                "ResourcePath": "/health",
                "FullyQualifiedDomainName": "myapp-'$REGION'.example.com",
                "Port": 443,
                "RequestInterval": 30,
                "FailureThreshold": 3
              }' \
              --query 'HealthCheck.Id' --output text)
              
            # Create Route53 record with health check
            aws route53 change-resource-record-sets \
              --hosted-zone-id ${{ secrets.HOSTED_ZONE_ID }} \
              --change-batch '{
                "Changes": [{
                  "Action": "UPSERT",
                  "ResourceRecordSet": {
                    "Name": "myapp.example.com",
                    "Type": "A",
                    "SetIdentifier": "'$REGION'",
                    "Failover": "'$([ "$REGION" == "${{ inputs.primary_region || 'us-east-1' }}" ] && echo "PRIMARY" || echo "SECONDARY")'",
                    "HealthCheckId": "'$HEALTH_CHECK_ID'",
                    "AliasTarget": {
                      "HostedZoneId": "'$(aws route53 list-hosted-zones --query "HostedZones[?Name=='$REGION.example.com.'].Id" --output text)'",
                      "DNSName": "myapp-'$REGION'.example.com",
                      "EvaluateTargetHealth": true
                    }
                  }
                }]
              }'
          done
          
  test-failover:
    needs: configure-global-load-balancer
    runs-on: ubuntu-latest
    
    steps:
      - name: Simulate region failure
        run: |
          # Scale down primary region
          kubectl scale deployment myapp \
            --replicas=0 \
            --namespace=production \
            --context=k8s-${{ inputs.primary_region || 'us-east-1' }}
            
          # Wait for health checks to fail
          sleep 120
          
          # Verify traffic shifted to secondary
          for i in {1..10}; do
            RESPONSE_REGION=$(curl -s https://myapp.example.com/api/region)
            echo "Response from region: $RESPONSE_REGION"
            if [[ "$RESPONSE_REGION" != "${{ inputs.primary_region || 'us-east-1' }}" ]]; then
              echo "Failover successful!"
              break
            fi
            sleep 10
          done
          
          # Restore primary region
          kubectl scale deployment myapp \
            --replicas=5 \
            --namespace=production \
            --context=k8s-${{ inputs.primary_region || 'us-east-1' }}
```

## Best Practices Across All Scenarios

### 1. Image Security Scanning
```yaml
- name: Scan image for vulnerabilities
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ env.IMAGE }}
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    
- name: Upload scan results
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

### 2. Cost Optimization
```yaml
- name: Analyze deployment costs
  run: |
    # Use Kubecost or similar
    kubectl cost deployment myapp -n production
    
    # Tag resources for cost tracking
    kubectl label deployment myapp cost-center=engineering -n production
    kubectl label deployment myapp project=myapp -n production
    kubectl label deployment myapp environment=production -n production
```

### 3. Compliance Checking
```yaml
- name: Check compliance
  run: |
    # Use OPA for policy enforcement
    opa test policies/
    
    # Validate against CIS benchmarks
    kubectl apply --dry-run=server -f k8s/
```

### 4. Automated Rollback
```yaml
- name: Monitor deployment health
  run: |
    # Set up automatic rollback
    kubectl set image deployment/myapp \
      myapp=${{ env.NEW_IMAGE }} \
      -n production \
      --record
      
    # Monitor for 10 minutes
    for i in {1..20}; do
      READY=$(kubectl get deployment myapp -n production -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status}')
      if [[ "$READY" == "False" ]]; then
        echo "Deployment failed, rolling back"
        kubectl rollout undo deployment/myapp -n production
        exit 1
      fi
      sleep 30
    done
```

## The Reality

Container orchestration isn't just about running containers - it's about building resilient, scalable, multi-environment systems. These patterns work in the real world. Adapt them to your needs, but keep the principles:

1. **Build once, deploy everywhere**
2. **Test in isolation, deploy with confidence**
3. **Automate everything, trust nothing**
4. **Plan for failure, celebrate resilience**

Your containers are ready. Your orchestration is powerful. Ship it.