## Azure Login

```bash
az login
```

## Azure VM commands

```bash
   95  az vm image terms accept --publisher resf --offer rockylinux-x86_64
   96  az vm image terms accept --publisher resf --offer rockylinux-x86_64 --pln
   97  az vm image terms accept --publisher resf --offer rockylinux-x86_64 --plan
   98  az vm image terms accept --urn resf:rockylinux-x86_64:9-lvm:9.6.20250531
```

## Azure Images

```bash
az vm image list --publisher resf --offer rockylinux-x86_64 --sku 9-lvm --all --output table
```