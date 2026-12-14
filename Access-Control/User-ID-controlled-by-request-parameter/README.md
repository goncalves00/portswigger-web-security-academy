
# User ID Controlled by Request Parameter

## 1. Overview

Este laboratório aborda uma vulnerabilidade de controle de acesso (Broken Access Control), na qual a aplicação utiliza um identificador de usuário fornecido por meio de um parâmetro da requisição HTTP para determinar quais informações devem ser apresentadas.

## 2. Vulnerability Classification

- **Category:** Access Control
- **Vulnerability:** Insecure Direct Object Reference (IDOR)
- **Platform:** PortSwigger Web Security Academy

## 3. Lab Objective

Identificar e analisar uma falha de controle de acesso relacionada à manipulação de identificadores de usuários em requisições HTTP.

## 4. Technical Analysis

Nesta seção, será documentado o comportamento da aplicação, a análise das requisições HTTP e as evidências observadas durante a execução do laboratório.

## 5. Evidence

As capturas de tela serão utilizadas para demonstrar os pontos relevantes da análise.

## 6. Security Impact

Descrever os possíveis impactos decorrentes da ausência de mecanismos adequados de autorização.

## 7. Remediation

Implementar verificações de autorização no servidor, garantindo que cada usuário somente possa acessar os recursos para os quais possui permissão.

## 8. References

- [PortSwigger - Access Control](https://portswigger.net/web-security/access-control)
- [OWASP](https://owasp.org/)
