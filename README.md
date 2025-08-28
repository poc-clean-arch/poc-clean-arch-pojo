# poc-clean-arch-pojo

## 📖 Descrição
Este projeto é uma **prova de conceito (POC)** para demonstrar que o **core** da aplicação [`poc-clean-arch-conceitual`](https://github.com/SEU_USUARIO/poc-clean-arch-conceitual) funciona perfeitamente em um ambiente **POJO** (Plain Old Java Object), sem dependências de frameworks.  

O projeto contém apenas:  
- **Lombok** (para reduzir boilerplate de código)  
- **Log4j** (para logging)  

---

## 🎯 Objetivo
Validar que o **domínio e casos de uso** do sistema de gestão de motoristas são independentes de frameworks e podem ser executados em um projeto simples, desde que sejam criadas **implementações das interfaces gateways**.  

---

## 🗂 Estrutura do Projeto
- **Core importado:** entidades e use cases copiados diretamente de `poc-clean-arch-conceitual`.  
- **Gateways implementados manualmente:** classes simples (sem Spring, sem JPA, etc.) que atendem aos contratos definidos no core.  

---