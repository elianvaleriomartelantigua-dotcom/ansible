# Laboratorio de Ansible

## Objetivo

Aprender a utilizar Ansible para automatizar tareas sobre múltiples servidores Docker utilizando un inventario y un playbook.

---

## Iniciar los contenedores

```bash
docker compose up -d
```

Verificar:

```bash
docker ps
```

---

## Ejecutar el Playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

---

## Verificar conexión

```bash
ansible docker -i inventory.ini -m ping
```

---

## Captura de pantalla

Agregar aquí la captura de la ejecución exitosa del playbook.

![Captura](captura.png)