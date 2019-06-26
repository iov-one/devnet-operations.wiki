1. `kubectl config use-context your_devnet_ctx`
2. `source scripts/seed_variables.sh` - make sure you copy the correct `seed_variables.sh` that corresponds to step 1
3. `lego --path=$certPath --email="$certEmail" --domains="*.$baseDomain" --dns="cloudflare" renew`
4. `cp "$certPath/certificates/_.$baseDomain.key" /tmp/cert.key`
5. `cp "$certPath/certificates/_.$baseDomain.crt" /tmp/cert.crt`
6. `kubectl create secret generic traefik-public-certs --from-file="/tmp/cert.crt" --from-file="/tmp/cert.key"`
7. `kubectl delete pod --selector app=traefik-public`