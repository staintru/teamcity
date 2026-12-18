# Домашнее задание к занятию 11 «Teamcity» - Шевляков Алексей Егорович

## Подготовка к выполнению

1. В Yandex Cloud создайте новый инстанс (4CPU4RAM) на основе образа `jetbrains/teamcity-server`.
2. Дождитесь запуска teamcity, выполните первоначальную настройку.
3. Создайте ещё один инстанс (2CPU4RAM) на основе образа `jetbrains/teamcity-agent`. Пропишите к нему переменную окружения `SERVER_URL: "http://<teamcity_url>:8111"`.
4. Авторизуйте агент.
5. Сделайте fork [репозитория](https://github.com/aragastmatb/example-teamcity).
6. Создайте VM (2CPU4RAM) и запустите [playbook](./infrastructure).

### Решение

![Настройка окружения](./000.png)

![Настройка окружения](./04.png)

*   **Измененный форк репозитория:** [https://github.com/staintru/example-teamcity]


## Основная часть

1. Создайте новый проект в teamcity на основе fork.

### Решение

- В TeamCity создан проект `Netology_CI` из URL форка


2. Сделайте autodetect конфигурации.

### Решение

- Выполнен **autodetect** конфигурации: Maven-шаг с `clean test`.

![Autodetect конфигурации](./15.png)


3. Сохраните необходимые шаги, запустите первую сборку master.

### Решение

![Первая сборка](./05.png)


4. Поменяйте условия сборки: если сборка по ветке `master`, то должен происходит `mvn clean deploy`, иначе `mvn clean test`.

### Решение

Настроены два шага Maven с parameter-based execution conditions:

| Шаг | Goals | Условие выполнения |
|---|---|---|
| `deploy` | `clean deploy` | `teamcity.build.branch equals master` (только `master`) |
| `test` | `clean test` | `teamcity.build.branch does-not-equal master` (все кроме `master`) |

![deploy and test](./09.png)


5. Для deploy будет необходимо загрузить [settings.xml](./teamcity/settings.xml) в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.

### Решение

![Change settings.xml](./17.png)


6. В pom.xml необходимо поменять ссылки на репозиторий и nexus.

### Решение

![pom.xml](./23.png)


7. Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.

### Решение

![Run](./11.png)


8. Мигрируйте `build configuration` в репозиторий.

### Решение

Подключена и настроена синхронизация с github


9. Создайте отдельную ветку `feature/add_reply` в репозитории.

### Решение

```
git checkout master
git pull
git checkout -b feature/add_reply
```


10. Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово `hunter`.
11. Дополните тест для нового метода на поиск слова `hunter` в новой реплике.

### Решение 10 и 11

Изменения в коде

- В `Welcomer.java` добавлен метод:
  ``` java
public String getHunterReply() {
    return "The hunter is watching.";
}
  ```

- В `WelcomerTest.java` добавлен тест:

  ``` java
@Test
public void testHunterReply() {
    Welcomer welcomer = new Welcomer();
    assertTrue(welcomer.getHunterReply().contains("hunter"));
}
  ```


12. Сделайте push всех изменений в новую ветку репозитория.

### Решение

  ```
git add .
git commit -m "Add hunter reply method and test"
git push --set-upstream origin feature/add_reply
  ```
![Change 1](./18.png)
![Change 2](./19.png)

13. Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.


### Решение

![Build 09](./12.png)


14. Внесите изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`.
15. Убедитесь, что нет собранного артефакта в сборке по ветке `master`.

### Решение 14 и 15

![Без артефактов](./07.png)


16. Настройте конфигурацию так, чтобы она собирала `.jar` в артефакты сборки.

### Решение

![Jar в артефакты](./21.png)


17. Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.

### Решение

![Jar в артефакты](./20.png)


18. Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.

- Сборка `master` (`#10`) — **Success**, `Tests passed: 5`, шаг `deploy` выполнен.
- Артефакт `plaindoll-0.0.2.jar` присутствует в Nexus (`maven-releases/org/netology/plaindoll/0.0.2`).
- Ветка `feature/add_reply` создана, метод и тест добавлены, push выполнен, merge в `master` выполнен.
- Конфигурация TeamCity мигрирована в репозиторий (`.teamcity/settings.kts`, `pom.xml`).

![Nexus](./22.png)


19. В ответе пришлите ссылку на репозиторий.

 **Актуальная конфигурация в репозитории:** [https://github.com/staintru/example-teamcity]


---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---


