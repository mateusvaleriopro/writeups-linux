# 🐧 Correção de Bootloader: Redirecionamento de Fallback EFI

Este repositório contém a documentação técnica (Writeup) de uma solução aplicada para resolver falhas de inicialização do **Parrot OS** em hardware com firmware UEFI proprietário (Notebooks Samsung Série Celeron).

## 📄 O Problema
Após a instalação, o dispositivo apresentava o erro `No Bootable Device`. O firmware UEFI não reconhecia o caminho padrão criado pelo instalador do Linux, exigindo um ajuste manual para o caminho de **fallback**.

## 🛠️ Tecnologias Utilizadas
* **Sistema Operacional:** Parrot OS (Base Debian)
* **Interface:** Terminal Linux (Bash)
* **Firmware:** UEFI (Unified Extensible Firmware Interface)

## 🚀 Resumo da Solução
A correção envolveu a montagem manual da partição EFI (ESP) via Live USB e o redirecionamento dos arquivos de boot para o diretório de leitura prioritária do hardware:

1. Montagem da partição `/dev/sda1`.
2. Criação do diretório `/EFI/BOOT`.
3. Cópia do binário `grubx64.efi` para `BOOTX64.EFI`.

## 📥 Documentação Completa
O detalhamento técnico passo a passo está disponível no arquivo PDF anexo neste repositório:
👉 **[Baixar Writeup em PDF](./Writeup_Boot_EFI.pdf)**

---
**Autor:** Mateus Valerio  
**Data:** 12 de Abril de 2026
