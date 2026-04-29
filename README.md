# 🔒 Spring Boot + SPIRE/Istio mTLS Zero-Trust (Northern Trust Patterns)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-blue.svg)](https://spring.io/projects/spring-boot)
[![SPIRE](https://img.shields.io/badge/SPIRE-1.8-orange.svg)](https://spiffe.io)
[![Istio](https://img.shields.io/badge/Istio-1.19-green.svg)](https://istio.io)

**Production zero-trust service mesh** - Built for \$2B AUM fintech (Northern Trust TRAMS)

## 🎬 Live Demo
```bash
git clone https://github.com/jacoballeza87/spire-mtls-demo
docker compose up
curl -H "Authorization: Bearer eyJ..." https://localhost:8080/api/portfolio