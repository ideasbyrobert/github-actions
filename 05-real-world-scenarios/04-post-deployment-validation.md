# Post-Deployment Validation: Enterprise-Grade Verification

## The Core Truth
Deployment is just the beginning. Real confidence comes from validation - automated, comprehensive, and continuous. Here's how enterprises verify deployments across Kubernetes, ArgoCD, Rancher, with artifacts stored in Artifactory.

## The Complete Validation Pipeline

### Overview
After deployment, we validate:
1. Container health and readiness
2. Service mesh connectivity
3. API contract testing
4. Performance benchmarks
5. Security compliance
6. Data integrity
7. Cross-region replication
8. Rollback readiness

```yaml
name: Post-Deployment Validation Suite
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options:
          - staging
          - production
      deployment_id:
        description: 'Deployment ID from ArgoCD'
        required: true
      
  workflow_run:
    workflows: ["Container Orchestration Pipeline"]
    types: [completed]
    branches: [main]

env:
  ARTIFACTORY_URL: https://artifactory.company.com
  ARGOCD_SERVER: argocd.company.com
  RANCHER_URL: https://rancher.company.com
  VALIDATION_IMAGE: validation-suite:latest

jobs:
  fetch-deployment-info:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.info.outputs.image }}
      version: ${{ steps.info.outputs.version }}
      clusters: ${{ steps.info.outputs.clusters }}
      
    steps:
      - name: Get deployment details from ArgoCD
        id: info
        run: |
          # Login to ArgoCD
          argocd login ${{ env.ARGOCD_SERVER }} \
            --username admin \
            --password ${{ secrets.ARGOCD_PASSWORD }} \
            --insecure
          
          # Get deployment info
          APP_NAME="myapp-${{ inputs.environment || 'production' }}"
          DEPLOYMENT_INFO=$(argocd app get $APP_NAME -o json)
          
          # Extract image from deployment
          IMAGE=$(echo "$DEPLOYMENT_INFO" | jq -r '.status.summary.images[0]')
          VERSION=$(echo "$IMAGE" | cut -d: -f2)
          
          # Get target clusters from Rancher
          CLUSTERS=$(curl -s -H "Authorization: Bearer ${{ secrets.RANCHER_TOKEN }}" \
            "${{ env.RANCHER_URL }}/v3/clusters?labelSelector=environment=${{ inputs.environment }}" | \
            jq -r '.data[].id' | paste -sd "," -)
          
          echo "image=$IMAGE" >> $GITHUB_OUTPUT
          echo "version=$VERSION" >> $GITHUB_OUTPUT
          echo "clusters=$CLUSTERS" >> $GITHUB_OUTPUT
          
  validate-artifactory-artifacts:
    needs: fetch-deployment-info
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Verify artifacts in Artifactory
        run: |
          # Configure Artifactory CLI
          jfrog config add artifactory \
            --artifactory-url=${{ env.ARTIFACTORY_URL }} \
            --user=${{ secrets.ARTIFACTORY_USER }} \
            --password=${{ secrets.ARTIFACTORY_PASSWORD }}
          
          # Verify Docker image exists
          IMAGE_PATH="${{ needs.fetch-deployment-info.outputs.image }}"
          jfrog rt docker-pull "$IMAGE_PATH"
          
          # Download and verify SBOM
          SBOM_PATH="sbom/${IMAGE_PATH//[:\/]/_}-sbom.json"
          jfrog rt download "$SBOM_PATH" ./sbom.json
          
          # Verify signatures
          SIGNATURE_PATH="signatures/${IMAGE_PATH//[:\/]/_}.sig"
          jfrog rt download "$SIGNATURE_PATH" ./image.sig
          
          # Validate with cosign
          cosign verify \
            --key ${{ secrets.COSIGN_PUBLIC_KEY }} \
            --signature ./image.sig \
            "${{ env.ARTIFACTORY_URL }}/$IMAGE_PATH"
            
      - name: Check artifact metadata
        run: |
          # Get build info from Artifactory
          BUILD_NAME=$(echo "${{ needs.fetch-deployment-info.outputs.image }}" | cut -d/ -f2)
          BUILD_NUMBER="${{ needs.fetch-deployment-info.outputs.version }}"
          
          BUILD_INFO=$(jfrog rt build-show "$BUILD_NAME" "$BUILD_NUMBER" --format json)
          
          # Verify required metadata
          echo "$BUILD_INFO" | jq -e '.buildInfo.properties["qa.tested"] == "true"'
          echo "$BUILD_INFO" | jq -e '.buildInfo.properties["security.scanned"] == "true"'
          echo "$BUILD_INFO" | jq -e '.buildInfo.properties["compliance.verified"] == "true"'
          
  health-check-validation:
    needs: [fetch-deployment-info, validate-artifactory-artifacts]
    runs-on: ubuntu-latest
    strategy:
      matrix:
        cluster: ${{ fromJSON(format('[{0}]', needs.fetch-deployment-info.outputs.clusters)) }}
        
    steps:
      - uses: actions/checkout@v4
      
      - name: Connect to cluster via Rancher
        run: |
          # Get kubeconfig from Rancher
          curl -s -H "Authorization: Bearer ${{ secrets.RANCHER_TOKEN }}" \
            "${{ env.RANCHER_URL }}/v3/clusters/${{ matrix.cluster }}/kube-config" \
            -o kubeconfig.yaml
            
          export KUBECONFIG=$PWD/kubeconfig.yaml
          
      - name: Validate pod health
        run: |
          NAMESPACE="${{ inputs.environment || 'production' }}"
          
          # Check deployment status
          kubectl rollout status deployment/myapp -n $NAMESPACE --timeout=600s
          
          # Verify all pods are running
          PODS=$(kubectl get pods -n $NAMESPACE -l app=myapp -o json)
          
          # Check each pod
          echo "$PODS" | jq -r '.items[].metadata.name' | while read POD; do
            echo "Checking pod: $POD"
            
            # Verify pod conditions
            kubectl wait --for=condition=Ready pod/$POD -n $NAMESPACE --timeout=300s
            
            # Check container states
            CONTAINERS=$(kubectl get pod $POD -n $NAMESPACE -o json | \
              jq -r '.status.containerStatuses[]')
            
            echo "$CONTAINERS" | jq -e '.ready == true and .state.running != null'
            
            # Verify no restarts
            RESTART_COUNT=$(echo "$CONTAINERS" | jq -r '.restartCount')
            if [ "$RESTART_COUNT" -gt 0 ]; then
              echo "Warning: Pod $POD has $RESTART_COUNT restarts"
              kubectl logs $POD -n $NAMESPACE --previous || true
            fi
          done
          
      - name: Validate service endpoints
        run: |
          NAMESPACE="${{ inputs.environment || 'production' }}"
          
          # Get service endpoints
          ENDPOINTS=$(kubectl get endpoints myapp -n $NAMESPACE -o json)
          
          # Verify endpoints exist
          ENDPOINT_COUNT=$(echo "$ENDPOINTS" | jq '.subsets[0].addresses | length')
          echo "Found $ENDPOINT_COUNT endpoints"
          
          if [ "$ENDPOINT_COUNT" -eq 0 ]; then
            echo "Error: No endpoints found"
            exit 1
          fi
          
          # Test each endpoint
          echo "$ENDPOINTS" | jq -r '.subsets[0].addresses[].ip' | while read IP; do
            echo "Testing endpoint: $IP"
            
            # Health check
            kubectl run test-$RANDOM --rm -i --restart=Never --image=curlimages/curl -- \
              curl -f -m 10 "http://$IP:8080/health" || exit 1
              
            # Readiness check
            kubectl run test-$RANDOM --rm -i --restart=Never --image=curlimages/curl -- \
              curl -f -m 10 "http://$IP:8080/ready" || exit 1
          done
          
  istio-mesh-validation:
    needs: health-check-validation
    runs-on: ubuntu-latest
    if: ${{ inputs.environment == 'production' }}
    
    steps:
      - name: Validate Istio configuration
        run: |
          # Check Istio injection
          kubectl get namespace ${{ inputs.environment }} -o json | \
            jq -e '.metadata.labels["istio-injection"] == "enabled"'
          
          # Verify sidecars are injected
          PODS=$(kubectl get pods -n ${{ inputs.environment }} -l app=myapp -o json)
          echo "$PODS" | jq -e '.items[].spec.containers[] | select(.name == "istio-proxy")'
          
      - name: Test service mesh connectivity
        run: |
          # Deploy test pod with sidecar
          kubectl apply -f - <<EOF
          apiVersion: v1
          kind: Pod
          metadata:
            name: mesh-test-client
            namespace: ${{ inputs.environment }}
            labels:
              app: mesh-test
              sidecar.istio.io/inject: "true"
          spec:
            containers:
            - name: client
              image: curlimages/curl
              command: ["sleep", "3600"]
          EOF
          
          # Wait for pod to be ready
          kubectl wait --for=condition=Ready pod/mesh-test-client -n ${{ inputs.environment }}
          
          # Test mTLS connectivity
          kubectl exec mesh-test-client -n ${{ inputs.environment }} -c client -- \
            curl -f "http://myapp.${{ inputs.environment }}.svc.cluster.local:8080/health"
            
          # Verify mTLS is enforced
          kubectl exec mesh-test-client -n ${{ inputs.environment }} -c istio-proxy -- \
            curl -s http://localhost:15000/stats/prometheus | grep -q "istio_tcp_connections_opened_ssl_total"
            
          # Cleanup
          kubectl delete pod mesh-test-client -n ${{ inputs.environment }}
          
      - name: Validate traffic policies
        run: |
          # Check VirtualService
          kubectl get virtualservice myapp -n ${{ inputs.environment }} -o json | \
            jq -e '.spec.http[0].route[0].destination.host == "myapp"'
            
          # Check DestinationRule
          kubectl get destinationrule myapp -n ${{ inputs.environment }} -o json | \
            jq -e '.spec.trafficPolicy.tls.mode == "ISTIO_MUTUAL"'
            
          # Verify circuit breaker
          kubectl get destinationrule myapp -n ${{ inputs.environment }} -o json | \
            jq -e '.spec.trafficPolicy.outlierDetection.consecutiveErrors == 5'
            
  api-contract-testing:
    needs: health-check-validation
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Pull contract tests from Artifactory
        run: |
          # Download contract test suite
          jfrog rt download \
            "contract-tests/myapp/${{ needs.fetch-deployment-info.outputs.version }}/contracts.tar.gz" \
            ./contracts.tar.gz
            
          tar -xzf contracts.tar.gz
          
      - name: Run contract tests
        run: |
          # Get service URL based on environment
          if [ "${{ inputs.environment }}" == "production" ]; then
            SERVICE_URL="https://api.company.com"
          else
            SERVICE_URL="https://api-staging.company.com"
          fi
          
          # Run Pact verification
          docker run --rm \
            -v $PWD/contracts:/contracts \
            -e PACT_BROKER_URL=${{ secrets.PACT_BROKER_URL }} \
            -e PACT_BROKER_TOKEN=${{ secrets.PACT_BROKER_TOKEN }} \
            pactfoundation/pact-cli:latest \
            verify \
            --provider-base-url=$SERVICE_URL \
            --provider-app-version=${{ needs.fetch-deployment-info.outputs.version }} \
            --publish-verification-results
            
      - name: OpenAPI schema validation
        run: |
          # Download OpenAPI spec from Artifactory
          jfrog rt download \
            "specs/myapp/${{ needs.fetch-deployment-info.outputs.version }}/openapi.yaml" \
            ./openapi.yaml
            
          # Validate API against schema
          docker run --rm \
            -v $PWD:/workspace \
            stoplight/spectral:latest \
            lint /workspace/openapi.yaml
            
          # Test actual endpoints against schema
          npm install -g @apidevtools/swagger-cli
          swagger-cli validate openapi.yaml
          
  performance-validation:
    needs: [health-check-validation, api-contract-testing]
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run load tests
        run: |
          # Pull performance test image from Artifactory
          docker pull ${{ env.ARTIFACTORY_URL }}/docker/performance-tests:latest
          
          # Determine endpoint
          if [ "${{ inputs.environment }}" == "production" ]; then
            ENDPOINT="https://api.company.com"
            USERS=100
            DURATION="5m"
          else
            ENDPOINT="https://api-staging.company.com"
            USERS=50
            DURATION="3m"
          fi
          
          # Run k6 performance tests
          docker run --rm \
            -v $PWD/tests/performance:/scripts \
            -e BASE_URL=$ENDPOINT \
            -e VUS=$USERS \
            -e DURATION=$DURATION \
            grafana/k6:latest \
            run /scripts/load-test.js \
            --out json=results.json
            
      - name: Analyze performance results
        run: |
          # Parse k6 results
          RESULTS=$(cat results.json | jq -s '.')
          
          # Check response time
          P95_RESPONSE_TIME=$(echo "$RESULTS" | jq -r '
            map(select(.type == "Point" and .metric == "http_req_duration" and .data.tags.status == "200"))
            | map(.data.value) | sort | .[length * 0.95 | floor]'
          )
          
          echo "P95 Response Time: ${P95_RESPONSE_TIME}ms"
          
          # Verify SLA
          if [ "${{ inputs.environment }}" == "production" ]; then
            MAX_P95=200  # 200ms for production
          else
            MAX_P95=500  # 500ms for staging
          fi
          
          if (( $(echo "$P95_RESPONSE_TIME > $MAX_P95" | bc -l) )); then
            echo "Performance SLA violated: ${P95_RESPONSE_TIME}ms > ${MAX_P95}ms"
            exit 1
          fi
          
          # Check error rate
          ERROR_RATE=$(echo "$RESULTS" | jq -r '
            map(select(.type == "Point" and .metric == "http_req_failed"))
            | (map(select(.data.value == true)) | length) / length * 100'
          )
          
          echo "Error Rate: ${ERROR_RATE}%"
          
          if (( $(echo "$ERROR_RATE > 1" | bc -l) )); then
            echo "Error rate too high: ${ERROR_RATE}%"
            exit 1
          fi
          
      - name: Upload results to Artifactory
        if: always()
        run: |
          # Create performance report
          jq -n \
            --arg version "${{ needs.fetch-deployment-info.outputs.version }}" \
            --arg env "${{ inputs.environment }}" \
            --arg p95 "$P95_RESPONSE_TIME" \
            --arg errors "$ERROR_RATE" \
            --arg timestamp "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
            '{
              version: $version,
              environment: $env,
              metrics: {
                p95_response_time_ms: $p95,
                error_rate_percent: $errors
              },
              timestamp: $timestamp
            }' > performance-report.json
            
          # Upload to Artifactory
          jfrog rt upload \
            performance-report.json \
            "performance-reports/myapp/${{ inputs.environment }}/$(date +%Y%m%d-%H%M%S).json"
            
  security-compliance-validation:
    needs: fetch-deployment-info
    runs-on: ubuntu-latest
    
    steps:
      - name: Run runtime security scan
        run: |
          # Deploy Falco for runtime security monitoring
          helm repo add falcosecurity https://falcosecurity.github.io/charts
          helm install falco falcosecurity/falco \
            --namespace falco-system \
            --create-namespace \
            --set falco.grpc.enabled=true \
            --set falco.grpcOutput.enabled=true
            
          # Wait for Falco to be ready
          kubectl wait --for=condition=Ready pods -l app.kubernetes.io/name=falco -n falco-system
          
          # Run security validation tests
          kubectl apply -f - <<EOF
          apiVersion: batch/v1
          kind: Job
          metadata:
            name: security-validation
            namespace: ${{ inputs.environment }}
          spec:
            template:
              spec:
                containers:
                - name: validator
                  image: ${{ env.ARTIFACTORY_URL }}/docker/security-validator:latest
                  env:
                  - name: TARGET_NAMESPACE
                    value: "${{ inputs.environment }}"
                  - name: APP_NAME
                    value: "myapp"
                restartPolicy: Never
          EOF
          
          # Wait for job completion
          kubectl wait --for=condition=complete job/security-validation -n ${{ inputs.environment }} --timeout=600s
          
          # Check for security violations
          kubectl logs -n falco-system -l app.kubernetes.io/name=falco --tail=1000 | \
            grep -i "warning\|error\|critical" | grep -v "Skipping" || true
            
      - name: Validate security policies
        run: |
          # Check Pod Security Standards
          kubectl get namespace ${{ inputs.environment }} -o json | \
            jq -e '.metadata.labels["pod-security.kubernetes.io/enforce"] == "restricted"'
            
          # Verify NetworkPolicies
          kubectl get networkpolicy -n ${{ inputs.environment }} -o json | \
            jq -e '.items | length > 0'
            
          # Check RBAC
          kubectl get rolebindings,clusterrolebindings -n ${{ inputs.environment }} -o json | \
            jq -e '.items[] | select(.subjects[].name == "myapp-service-account")'
            
      - name: Scan running containers
        run: |
          # Get all running containers
          PODS=$(kubectl get pods -n ${{ inputs.environment }} -l app=myapp -o json)
          
          echo "$PODS" | jq -r '.items[].metadata.name' | while read POD; do
            echo "Scanning pod: $POD"
            
            # Run Trivy on running container
            kubectl exec -n ${{ inputs.environment }} $POD -- \
              sh -c "wget -qO- https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /tmp"
              
            kubectl exec -n ${{ inputs.environment }} $POD -- \
              /tmp/trivy fs / --security-checks vuln,config --severity HIGH,CRITICAL
          done
          
  data-integrity-validation:
    needs: [health-check-validation, security-compliance-validation]
    runs-on: ubuntu-latest
    if: ${{ inputs.environment == 'production' }}
    
    steps:
      - name: Validate database consistency
        run: |
          # Connect to primary database
          kubectl run db-validator --rm -i --restart=Never \
            --image=postgres:15 \
            --env="PGPASSWORD=${{ secrets.DB_PASSWORD }}" \
            -- psql -h ${{ secrets.PRIMARY_DB_HOST }} -U postgres -d myapp -c "
              SELECT 
                'Primary DB Stats' as source,
                COUNT(*) as total_records,
                MAX(updated_at) as last_update,
                pg_database_size('myapp') as db_size
              FROM aggregated_data;
            "
            
          # Check read replicas
          for REPLICA in ${{ secrets.DB_REPLICAS }}; do
            kubectl run db-validator-$RANDOM --rm -i --restart=Never \
              --image=postgres:15 \
              --env="PGPASSWORD=${{ secrets.DB_PASSWORD }}" \
              -- psql -h $REPLICA -U postgres -d myapp -c "
                SELECT 
                  '$REPLICA' as replica,
                  COUNT(*) as total_records,
                  MAX(updated_at) as last_update,
                  pg_last_wal_replay_lsn() as replay_lsn,
                  EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())) as lag_seconds
                FROM aggregated_data;
              "
          done
          
      - name: Validate cache consistency
        run: |
          # Check Redis cluster
          kubectl run redis-validator --rm -i --restart=Never \
            --image=redis:7-alpine \
            -- redis-cli -h ${{ secrets.REDIS_CLUSTER }} --cluster check
            
          # Verify cache hit rates
          kubectl exec -n ${{ inputs.environment }} deployment/myapp -- \
            curl -s http://localhost:9090/metrics | grep -E "cache_hit_rate|cache_miss_total"
            
      - name: Cross-region data validation
        run: |
          # Check data synchronization across regions
          for REGION in us-east-1 eu-west-1 ap-southeast-1; do
            echo "Checking region: $REGION"
            
            # Get record count from each region
            kubectl --context=k8s-$REGION run data-check-$RANDOM --rm -i --restart=Never \
              --image=curlimages/curl \
              -- curl -s "http://myapp.${{ inputs.environment }}.svc.cluster.local:8080/api/data/count"
          done
          
  chaos-engineering-validation:
    needs: [health-check-validation, data-integrity-validation]
    runs-on: ubuntu-latest
    if: ${{ inputs.environment == 'staging' }}
    
    steps:
      - name: Install Litmus Chaos
        run: |
          kubectl apply -f https://litmuschaos.github.io/litmus/litmus-operator-v2.14.0.yaml
          
          # Install chaos experiments
          kubectl apply -f https://hub.litmuschaos.io/api/chaos/2.14.0?file=charts/generic/experiments.yaml
          
      - name: Run chaos experiments
        run: |
          # Pod delete experiment
          kubectl apply -f - <<EOF
          apiVersion: litmuschaos.io/v1alpha1
          kind: ChaosEngine
          metadata:
            name: pod-delete-chaos
            namespace: ${{ inputs.environment }}
          spec:
            appinfo:
              appns: ${{ inputs.environment }}
              applabel: "app=myapp"
              appkind: deployment
            engineState: active
            experiments:
            - name: pod-delete
              spec:
                components:
                  env:
                  - name: TOTAL_CHAOS_DURATION
                    value: "60"
                  - name: CHAOS_INTERVAL
                    value: "10"
                  - name: FORCE
                    value: "false"
          EOF
          
          # Wait for experiment to complete
          sleep 90
          
          # Verify application recovered
          kubectl wait --for=condition=Ready pods -l app=myapp -n ${{ inputs.environment }} --timeout=300s
          
          # Check metrics during chaos
          kubectl exec -n ${{ inputs.environment }} deployment/myapp -- \
            curl -s http://localhost:9090/metrics | grep -E "http_requests_total|error_rate"
            
  rollback-readiness-validation:
    needs: [health-check-validation, performance-validation]
    runs-on: ubuntu-latest
    
    steps:
      - name: Verify rollback mechanisms
        run: |
          # Check if previous version exists in Artifactory
          CURRENT_VERSION="${{ needs.fetch-deployment-info.outputs.version }}"
          PREVIOUS_VERSION=$(jfrog rt search "docker/myapp/*" --sort-by=created --sort-order=desc --limit=2 | \
            jq -r '.[1].path' | rev | cut -d: -f1 | rev)
            
          echo "Current version: $CURRENT_VERSION"
          echo "Previous version: $PREVIOUS_VERSION"
          
          # Verify previous version is available
          jfrog rt docker-pull "${{ env.ARTIFACTORY_URL }}/docker/myapp:$PREVIOUS_VERSION"
          
      - name: Test ArgoCD rollback
        run: |
          # Get current revision
          CURRENT_REVISION=$(argocd app get myapp-${{ inputs.environment }} -o json | \
            jq -r '.status.sync.revision')
            
          # Get previous revision
          PREVIOUS_REVISION=$(argocd app history myapp-${{ inputs.environment }} -o json | \
            jq -r '.items[-2].revision')
            
          echo "Current revision: $CURRENT_REVISION"
          echo "Previous revision: $PREVIOUS_REVISION"
          
          # Verify rollback is possible
          argocd app rollback myapp-${{ inputs.environment }} $PREVIOUS_REVISION --dry-run
          
      - name: Validate backup availability
        run: |
          # Check database backups
          kubectl exec -n ${{ inputs.environment }} deployment/backup-controller -- \
            restic snapshots --repo=${{ secrets.BACKUP_REPO }}
            
          # Verify latest backup is recent
          LATEST_BACKUP=$(kubectl exec -n ${{ inputs.environment }} deployment/backup-controller -- \
            restic snapshots --repo=${{ secrets.BACKUP_REPO }} --json | \
            jq -r '.[0].time')
            
          BACKUP_AGE=$(($(date +%s) - $(date -d "$LATEST_BACKUP" +%s)))
          if [ $BACKUP_AGE -gt 3600 ]; then
            echo "Warning: Latest backup is older than 1 hour"
          fi
          
  generate-validation-report:
    needs: [
      validate-artifactory-artifacts,
      health-check-validation,
      istio-mesh-validation,
      api-contract-testing,
      performance-validation,
      security-compliance-validation,
      data-integrity-validation,
      rollback-readiness-validation
    ]
    runs-on: ubuntu-latest
    if: always()
    
    steps:
      - name: Collect all validation results
        run: |
          # Create comprehensive report
          cat > validation-report.json <<EOF
          {
            "deployment": {
              "version": "${{ needs.fetch-deployment-info.outputs.version }}",
              "environment": "${{ inputs.environment }}",
              "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
              "deployment_id": "${{ inputs.deployment_id }}"
            },
            "validations": {
              "artifactory": "${{ needs.validate-artifactory-artifacts.result }}",
              "health_check": "${{ needs.health-check-validation.result }}",
              "service_mesh": "${{ needs.istio-mesh-validation.result }}",
              "api_contracts": "${{ needs.api-contract-testing.result }}",
              "performance": "${{ needs.performance-validation.result }}",
              "security": "${{ needs.security-compliance-validation.result }}",
              "data_integrity": "${{ needs.data-integrity-validation.result }}",
              "rollback_ready": "${{ needs.rollback-readiness-validation.result }}"
            },
            "overall_status": "${{ 
              contains(needs.*.result, 'failure') && 'failed' || 
              contains(needs.*.result, 'cancelled') && 'cancelled' || 
              'passed' 
            }}"
          }
          EOF
          
      - name: Generate HTML report
        run: |
          # Create detailed HTML report
          python3 -m pip install jinja2
          
          cat > generate_report.py <<'EOF'
          import json
          import sys
          from jinja2 import Template
          
          with open('validation-report.json', 'r') as f:
              data = json.load(f)
          
          template = Template('''
          <!DOCTYPE html>
          <html>
          <head>
              <title>Post-Deployment Validation Report</title>
              <style>
                  body { font-family: Arial, sans-serif; margin: 20px; }
                  .header { background: #f0f0f0; padding: 20px; border-radius: 5px; }
                  .success { color: #28a745; }
                  .failure { color: #dc3545; }
                  .warning { color: #ffc107; }
                  table { border-collapse: collapse; width: 100%; margin-top: 20px; }
                  th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
                  th { background-color: #f2f2f2; }
              </style>
          </head>
          <body>
              <div class="header">
                  <h1>Post-Deployment Validation Report</h1>
                  <p><strong>Version:</strong> {{ deployment.version }}</p>
                  <p><strong>Environment:</strong> {{ deployment.environment }}</p>
                  <p><strong>Timestamp:</strong> {{ deployment.timestamp }}</p>
                  <p><strong>Overall Status:</strong> 
                      <span class="{% if overall_status == 'passed' %}success{% else %}failure{% endif %}">
                          {{ overall_status|upper }}
                      </span>
                  </p>
              </div>
              
              <h2>Validation Results</h2>
              <table>
                  <tr>
                      <th>Validation Type</th>
                      <th>Status</th>
                      <th>Details</th>
                  </tr>
                  {% for test, status in validations.items() %}
                  <tr>
                      <td>{{ test|replace('_', ' ')|title }}</td>
                      <td class="{% if status == 'success' %}success{% elif status == 'failure' %}failure{% else %}warning{% endif %}">
                          {{ status|upper }}
                      </td>
                      <td>View logs in GitHub Actions</td>
                  </tr>
                  {% endfor %}
              </table>
          </body>
          </html>
          ''')
          
          html = template.render(**data)
          with open('validation-report.html', 'w') as f:
              f.write(html)
          EOF
          
          python3 generate_report.py
          
      - name: Upload reports to Artifactory
        run: |
          # Create report bundle
          tar -czf validation-report-${{ inputs.deployment_id }}.tar.gz \
            validation-report.json \
            validation-report.html
            
          # Upload to Artifactory
          jfrog rt upload \
            validation-report-${{ inputs.deployment_id }}.tar.gz \
            "validation-reports/myapp/${{ inputs.environment }}/"
            
          # Set properties
          jfrog rt set-props \
            "validation-reports/myapp/${{ inputs.environment }}/validation-report-${{ inputs.deployment_id }}.tar.gz" \
            "version=${{ needs.fetch-deployment-info.outputs.version }};status=${{ 
              contains(needs.*.result, 'failure') && 'failed' || 'passed' 
            }};environment=${{ inputs.environment }}"
            
      - name: Update deployment status
        if: always()
        run: |
          # Update ArgoCD with validation results
          argocd app patch myapp-${{ inputs.environment }} --type merge -p '{
            "metadata": {
              "annotations": {
                "validation.status": "${{ 
                  contains(needs.*.result, 'failure') && 'failed' || 'passed' 
                }}",
                "validation.timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
                "validation.run": "'${{ github.run_id }}'"
              }
            }
          }'
          
      - name: Send notifications
        if: failure()
        run: |
          # Send Slack notification
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -H 'Content-type: application/json' \
            -d '{
              "text": "Post-deployment validation failed for '${{ inputs.environment }}'",
              "attachments": [{
                "color": "danger",
                "fields": [
                  {"title": "Version", "value": "'${{ needs.fetch-deployment-info.outputs.version }}'", "short": true},
                  {"title": "Environment", "value": "'${{ inputs.environment }}'", "short": true},
                  {"title": "Failed Checks", "value": "'$(echo '${{ toJSON(needs.*.result) }}' | jq -r 'map(select(. == "failure")) | length')'", "short": true},
                  {"title": "Action", "value": "<'${{ github.server_url }}'/'${{ github.repository }}'/actions/runs/'${{ github.run_id }}'|View Details>", "short": true}
                ]
              }]
            }'
            
      - name: Create GitHub Issue on failure
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            const issue = await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Post-deployment validation failed for ${context.payload.inputs.environment}`,
              body: `## Validation Failure
              
              **Version**: ${needs.fetch-deployment-info.outputs.version}
              **Environment**: ${context.payload.inputs.environment}
              **Run**: ${context.runId}
              
              ### Failed Validations
              ${Object.entries(needs)
                .filter(([_, job]) => job.result === 'failure')
                .map(([name, _]) => `- [ ] ${name}`)
                .join('\n')}
              
              [View Full Results](${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId})
              `,
              labels: ['validation-failure', 'deployment', context.payload.inputs.environment]
            });
```

## Validation Scenarios by Environment

### Staging Validations
```yaml
# Additional chaos testing and experimental features
- chaos-engineering-validation
- canary-analysis
- a-b-testing-validation
- feature-flag-validation
```

### Production Validations
```yaml
# More stringent checks and monitoring
- multi-region-validation
- disaster-recovery-readiness
- compliance-audit
- sla-verification
```

## Integration with Monitoring

### Prometheus Queries
```yaml
# Response time validation
http_request_duration_seconds{quantile="0.95",job="myapp"} < 0.2

# Error rate validation
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) < 0.01

# Throughput validation
rate(http_requests_total[1m]) > 100
```

### Grafana Dashboards
```yaml
- name: Create validation dashboard
  run: |
    # Import dashboard to Grafana
    curl -X POST \
      -H "Authorization: Bearer ${{ secrets.GRAFANA_TOKEN }}" \
      -H "Content-Type: application/json" \
      -d @validation-dashboard.json \
      https://grafana.company.com/api/dashboards/db
```

## The Validation Philosophy

1. **Trust but Verify** - Every deployment gets validated
2. **Fail Fast** - Quick checks first, expensive checks later
3. **Progressive Validation** - Start narrow, expand coverage
4. **Automated Recovery** - When possible, self-heal
5. **Evidence Collection** - Every check leaves an audit trail

## Key Takeaways

Post-deployment validation isn't optional - it's your safety net. This pipeline:
- Validates across all layers (infrastructure, application, data)
- Integrates with your existing tools (ArgoCD, Rancher, Artifactory)
- Provides actionable feedback
- Maintains audit trails
- Enables confident rollbacks

Your deployment succeeded. Now prove it works.