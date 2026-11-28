# Guía de Recuperación de Arranque UEFI (HAOS x86-64)

Si la BIOS del servidor All-in-One pierde el puntero de arranque o se restablece a modo Legacy tras un corte repentino de energía:

 1. **Configurar BIOS:** - Modo de arranque: **UEFI** - Secure Boot: **Disabled**
 2. **Reparar desde USB Live (Ubuntu / Kali):** ```bash sudo apt update && sudo apt install -y efibootmgr sudo efibootmgr --create --disk /dev/sda --part 1 --label "HAOS" --loader '\\EFI\\BOOT\\bootx64.efi'```
