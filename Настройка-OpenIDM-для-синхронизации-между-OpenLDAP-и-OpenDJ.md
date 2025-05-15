## Введение

В этом руководстве описана настройка двунаправленной синхронизации между OpenLDAP и OpenDJ. Изменения, внесенные в OpenLDAP, будут автоматически отражаться в OpenDJ, и наоборот.

## Настройка OpenIDM

Развертывание OpenIDM описано в [документации](https://doc.openidentityplatform.org/openidm/install-guide/). Предполагается, что OpenIDM у уже установлен и готов к настройке.

## Настройка источников данных

### Настройка OpenLDAP

Если у вас еще не установлен OpenLDAP, установите его как описано в [документации](https://www.openldap.org/software/release/install.html). Или можете воспользоваться образом [Docker](https://hub.docker.com/r/bitnami/openldap/). В статье мы будем использовать именно такой подход.

Скачайте файл с тестовыми данными [openldap-data.ldif](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/files/openidm-openldap-dj/openldap-data.ldif) с GitHub и поместите его в каталог `./ldifs` который будет использоваться для монтирования в контейнерю

Запустите Docker контейнер OpenLDAP командой

```
 docker run --name openldap \
  -p 2389:1389 -p 2636:1636 \
  --env LDAP_ADMIN_USERNAME=admin \
  --env LDAP_ADMIN_PASSWORD=adminpassword \
  --env LDAP_ROOT=dc=example,dc=com \
  --env LDAP_ADMIN_DN=cn=admin,dc=example,dc=com \
  -v ./ldifs:/ldifs \
  bitnami/openldap:latest
```

После старта OpenLDAP проверьте, что данные загружены, выполнив команду

```
ldapsearch -x -H ldap://localhost:2389 -D "cn=admin,dc=example,dc=com" \
 -w adminpassword -b "dc=example,dc=com" "(objectClass=inetOrgPerson)" | grep dn
dn: cn=user01,ou=users,dc=example,dc=com
dn: cn=user02,ou=users,dc=example,dc=com
```

Скачайте с GitHub файл конфигурации подключения к OpenLDAP [provisioner.openicf-openldap.json](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/files/openidm-openldap-dj/provisioner.openicf-openldap.json) и скопируйте его в каталог `conf` OpenIDM.

Файл уже настроен в соответствии с параметрами подключения к OpenLDAP в контейнере Docker и не требует изменений.

### Настройка OpenDJ

Если у вас не установлен OpenDJ, установите его, как описано в [документации](https://doc.openidentityplatform.org/opendj/install-guide).

Скачайте с GitHub файл с тестовыми данными [Example.ldif](https://raw.githubusercontent.com/OpenIdentityPlatform/OpenIDM/refs/heads/master/openidm-zip/src/main/resources/samples/internal-common/data/Example.ldif).

Выполните первоначальную настройку OpenDJ и импортируйте данные следующей командой:

```
 cd /path/to/opendj
 
 ./setup --cli \
--hostname localhost \
--ldapPort 1389 \
--rootUserDN "cn=Directory Manager" \
--rootUserPassword password \
--adminConnectorPort 4444 \
--baseDN dc=com \
--ldifFile /path/to/Example.ldif \
--acceptLicense \
--no-prompt
...
Configuring Directory Server ..... Done.
Creating Base Entry dc=com ..... Done.
Starting Directory Server ....... Done.
...
```

Скачайте с GitHub файл конфигурации подключения к OpenDJ [provisioner.openicf-ldap.json](https://raw.githubusercontent.com/OpenIdentityPlatform/OpenIDM/refs/heads/master/openidm-zip/src/main/resources/samples/provisioners/provisioner.openicf-ldap.json) и скопируйте его в каталог `conf` OpenIDM. 

Файл можно оставить без изменений, он уже настроен в соответствии с параметрами подключения к OpenDJ по умолчанию.

## Настройка синхронизации OpenLDAP → OpenDJ

Откройте консоль администратора OpenIDM по адресу [http://localhost:8080/admin](http://localhost:8080/admin). Введите в поля логин и пароль значение `openidm-admin`.  

В верхнем меню откройте **Configure → Mappings** и создайте mapping **openldap → user** как показано на рисунке ниже.

![OpenLDAP -> Managed User Mapping](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/images/openidm-openldap-dj/0-openldap-user-mapping.png)

Откройте созданный mapping **systemOpenldapAccount_managedUser** и на вкладке **Properties** настройте соответствия полей как показано в таблице

| **Source** | **Target** |
| --- | --- |
| uid | userName |
| cn | cn |
| sn | sn |
| givenName | givenName |
| mail | mail |
| telephoneNumber | telephoneNumber |

На вкладке Behaviors настройте поведение при различных ситуациях синхронизации.

| **Situation** | **Action** |
| --- | --- |
| Ambiguous | Ignore |
| Source Missing | Delete |
| Missing | Ignore |
| Found Already Linked | Exception |
| Unqualified | Delete |
| Unassigned | Ignore |
| Link Only | Exception |
| Target Ignored | Ignore |
| Source Ignored | Ignore |
| All Gone | Ignore |
| Confirmed | Update |
| Found | Ignore |
| Absent | Create |

Сохраните изменения.

На вкладке Mappings создайте еще один mapping как показано на рисунке ниже

![Managed User -> OpenDJ Mapping](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/images/openidm-openldap-dj/1-user-opendj-mapping.png)

Откройте настройки созданного mapping **managedUser_systemLdapAccounts** и на вкладке **Properties** настройте соотвествия полей как указано в теблице ниже:

| **Source** | **Target** | **Transformation scrip**t |
| --- | --- | --- |
| userName | uid |  |
| sn | sn |  |
|  | cn | `source.cn || (source.givenName + ' ' + source.sn)` |
| givenName | givenName |  |
| mail | mail |  |
| description | description |  |
| telephoneNumber | telephoneNumber |  |

Для поля `description` укажите значение по умолчанию `Created in OpenIDM`

На вкладке Behaviors настройте поведение при различных ситуациях синхронизации:

| **Situation** | **Action** |
| --- | --- |
| Ambiguous | Ignore |
| Source Missing | Delete |
| Missing | Ignore |
| Found Already Linked | Exception |
| Unqualified | Delete |
| Unassigned | Ignore |
| Link Only | Exception |
| Target Ignored | Ignore |
| Source Ignored | Ignore |
| All Gone | Ignore |
| Confirmed | Update |
| Found | Update |
| Absent | Create |

На этой же вкладке в разделе **Situational Event Scripts** добавьте скрипт для события onCreate.

```jsx
target.dn = 'uid=' + source.userName + ',ou=People,dc=example,dc=com';
```

## Настройка синхронизации OpenDJ → OpenLDAP

Создайте синхронизацию OpenDJ → Managed User

В поле **Linked Mapping** выберите **managedUser_systemLdapAccounts.**

Откройте созданный mapping **systemLdapAccount_managedUser** и на вкладке **Properties** настройте соответствия полей как показано в таблице

| **Source** | **Target** |
| --- | --- |
| uid | userName |
| sn | sn |
| givenName | givenName |
| mail | mail |
| telephoneNumber | telephoneNumber |

На вкладке Behaviors настройте поведение.

| **Sutiation** | **Action** |
| --- | --- |
| Ambiguous | Ignore |
| Source Missing | Delete |
| Missing | Ignore |
| Found Already Linked | Exception |
| Unqualified | Delete |
| Unassigned | Ignore |
| Link Only | Exception |
| Target Ignored | Ignore |
| Source Ignored | Ignore |
| All Gone | Ignore |
| Confirmed | Update |
| Found | Ignore |
| Absent | Create |

Создайте mapping **Managed User → OpenLDAP**

![Managed User -> OpenLDAP Mapping](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/images/openidm-openldap-dj/2-user-openldap-mapping.png)

При создании настройку **Linked Mapping** установите в **systemOpenldapAccount_managedUser**. 

В созданном mapping **managedUser_systemOpenldapAccount** настройте соотвествие:

| Source | Target | Transformation Script |
| --- | --- | --- |
| userName | dn | `'CN=' + source + ',CN=Users,DC=example,DC=org'` |
| givenName | givenName |  |
| sn | sn |  |
|  | cn | `source.displayName || (source.givenName + ' ' + source.sn)` |
| description | description |  |
| telephoneNumber | telephoneNumber |  |
| userName | sAMAccountName |  |

На вкладке Behaviors настройте поведение аналогично mapping **managedUser_systemLdapAccounts**.

## Проверка решения

### Синхронизация OpenLDAP → OpenDJ

В консоли администратора выберите Mapping **systemOpenldapAccount_managedUser** и нажмите кнопку Reconcile.

В консоли администратора перейдите в список Manage → User. В списке пользователей появятся учетные записи из OpenLDAP

![Managed User List from OpenLDAP](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/images/openidm-openldap-dj/3-openldap-managed-user-list.png)

В консоли администратора выберите Mapping **managedUser_systemLdapAccounts** и нажмите кнопку Reconcile. После успешной синхронизации в OpenDJ появятся созданные в Managed Users записи из OpenLDAP.

Проверьте наличие учетной записи командой

```
./opendj/bin/ldapsearch -p 1389 -b dc=example,dc=com  "(uid=user01)" uid
dn: uid=user01,ou=People,dc=example,dc=com
uid: user01
```

### Синхронизация OpenDJ → OpenLDAP

В консоли администратора в разделе **Configure → Mappings** выберите mapping  **systemLdapAccount_managedUser.** И нажмите кнопку Reconcile. 

Перейдите в раздел **Manage → User**. 

В списке пользователей появятся учетные записи из OpenDJ

![OpenLDAP + OpenDJ managed user list](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenIDM/images/openidm-openldap-dj/4-openldap-opendj-managed-user-list.png)

Далее выберите mapping **managedUser_systemOpenldapAccount** и нажмите Reconcile.

После успешной синхронизации в OpenLDAP появятся учетные записи из OpenDJ.

Проверьте их наличие командой

```
ldapsearch -x -H ldap://localhost:2389 -D "cn=admin,dc=example,dc=com" \
 -w adminpassword -b "dc=example,dc=com" "(objectClass=inetOrgPerson)" | grep cn=bjensen

dn: cn=bjensen,ou=users,dc=example,dc=com
```