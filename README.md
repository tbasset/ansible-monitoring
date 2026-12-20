# ansible-monitoring

Stack de supervision **Icinga2 / Icinga Web 2** (projet séparé de
[ansible-foreman](https://github.com/LOXDA/ansible-foreman)).

## Architecture

| Rôle | Hôte | Rôle Ansible |
|------|------|--------------|
| Base de données | `mon-db.*` | `geerlingguy.mysql` |
| Serveur Icinga2 (app) | `mon-app.*` | `icinga.icinga.icinga2` |
| Serveurs satellite Icinga2 | `mon-sat.*` | `icinga.icinga.icinga2` |
| Interface Web | `mon-web.*` | `icinga.icinga.icingaweb2` + `geerlingguy.apache` |

Les agents Icinga2 sont déployés sur tous les hôtes via `monitoring_agent.yml`
(pile `icinga.icinga.repos` + `icinga.icinga.icinga2`).

## Déploiement

```bash
# Installation des dépendances (venv)
virtualenv -p python3 .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/ansible-galaxy collection install -r requirements.yml
.venv/bin/ansible-galaxy role install -r requirements.yml

# Création des instances OpenStack (groupes opn_*)
.venv/bin/ansible-playbook -i inventory/opn playbooks/create_instance.yml --limit monitoring

# Déploiement de la stack Icinga2 (db, web, app, sat)
.venv/bin/ansible-playbook -i inventory/opn playbooks/deploy_monitoring.yml

# Déploiement des agents sur tous les hôtes de l'inventaire
.venv/bin/ansible-playbook -i inventory/opn playbooks/monitoring/monitoring_agent.yml
```

Pour superviser les hôtes gérés par Foreman, combiner les inventaires :

```bash
.venv/bin/ansible-playbook -i inventory/opn -i /path/to/ansible-foreman/inventory/foreman.yaml \
  playbooks/monitoring/monitoring_agent.yml --limit 'foreman_opn_os_debian'
```

## Inventaire

- `inventory/opn/` et `inventory/lab5/` : environnements de lab.
- Les stanzas des groupes `tfm_*` sont conservées : les host_vars des hôtes
  `mon-*` référencent `groups['tfm_app']`, `groups['tfm_db']`, ... pour générer
  les configurations Icinga2 des hôtes de la plateforme Foreman.
- Secrets : `inventory/opn/group_vars/monitoring/vault` (variables `vault_icinga*`).
  ⚠️ `vault_ca_certs_files` (utilisé par `monitoring_agent.yml` pour installer les
  CA) n'a pas été déplacé : il est toujours défini dans le vault `group_vars/all`
  d'`ansible-foreman`. À recopier dans ce vault si vous exécutez les agents sans
  l'inventaire foreman.

## Notes

- Ticket salt Icinga2 : `playbooks/monitoring/.icinga-server-ticketsalt`.
- `files/monitoring.yml` : exemple de playbook complet Icinga2/IcingaDB (référence).
