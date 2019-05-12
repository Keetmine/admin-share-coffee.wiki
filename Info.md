## АДМИНИСТРАТИВНАЯ ЧАСТЬ с отдельной авторизацией (логин/пароль)

### Техническое задание

- [ ] (1) Просмотр списка всех пользователей
- [ ] (2) Возможность создавать группы для пользователей отдел/департамент/группу (эту группу пользователь выбирает у себя на странице единоразово)
- [ ] (3) Возможность бана пользователей (на всегда - либо временно)
- [ ] (4) Возможность менять отдел/департамент/группу для каждого пользователь
- [ ] (5) Страница с историей активности пользователя
  - [ ] (5.1) На какие и когда события откликнулся
  - [ ] (5.2) Какие и когда события посетил
  - [ ] (5.3) Какие и когда были баны
  - [ ] (5.4) Фильтры по данным активности (даты, баны, посещенные события, отвергнутые события)
- [ ] (6) Управление событиями, список событий со статусами
  - [ ] (6.1) Создание события
  - [ ] (6.2) Задание периодичности
  - [ ] (6.3) Возможность задавать место проведения события на карте
  - [ ] (6.4) Добавить WYSIWYG-редактор для описания события. Например, editorjs.io
- [ ] (7) Детали события
  - [ ] (7.1) Список участников
  - [ ] (7.2) Расписание встреч на событие
  - [ ] (7.3) Расписание на подписки
- [ ] (8) Предусмотреть возможность авторизации админа через telegram. То есть любому пользователю может быть выставлен флаг админа и он сможет логинясь через telegram видеть админку.
- [ ] (9) 404

---

### Компоненты:

Административная часть с отдельной авторизацией (логин/пароль):

#### LAYOUT

```
    Шапка:
    <Header>
        <UserAvatar></UserAvatar>
        <UserName></UserName>
        <LogoutButton></LogoutButton>
    </Header>

    Панель названия раздела и т.п.
    <InfoPanel>...</InfoPanel>

    Содержимое
    <Content>
        ..... your components ...
    </Content>

  </Layout>
```

#### LOGIN:

    Форма для логина:
    <LoginForm>
        <AdminName></AdminName>
        <AdminPassword></AdminPassword>
        <LoginButton></LoginButton>
    </LoginForm>

#### USERS:

Просмотр списка всех пользователей {1} (+фильтрация? +сортировка?)

````
    <UserList>
        <UserData>
            <UserAvatar></UserAvatar> (?)
            <UserName></UserName>
            <GroupName>
              ```Смена группы для пользователя``` {4}
            </GroupName>
            <BanStatus> {3}
                ```Возможность бана пользователей
                  - временно
                  - навсегда```
                <BunButton></BunButton>
            </BanStatus>
            ...
        </UserData>
        ....
    </UserList>
````

#### GROUPS: aka DEPARTMENTS

Возможность создавать группы для пользователей

```
    <GroupList>
        <GroupData>
            <GroupName></GroupName> (+список участников? +дата создания?)
            <DeleteGroupButton>×</DeleteGroupButton>
        </GroupData>
        ...
    </GroupList>
    <AddGroupButton></AddGroupButton> {2}
```

#### USER LOG: {5} [???]

Страница с историей активности пользователя

```
    <Activities>
        <FilterInput></FilterInput>
        <FilterToggles> {5.4}
            <BansButton></BansButton> # показать/скрыть информацию с банами
            <SubscribedButton></SubscribedButton> # и т.п.
            <AttendedButton></AttendedButton>
            <Rejected></Rejected>
            <ResetAllTogglesButton></ResetAllTogglesButton>
        </FilterToggles>
        <ActivitiesList>
            <Date></Date>
            <ActivityInfo></ActivityInfo> {5.1} {5.2} {5.3}
        </ActivityList>
    </Activities>
```

#### EVENTS: {6, список событий со статусами}

Список событий со статусами

```
    <EventList> # список событий с краткой информацией
        <EventListItem>
            <Name></Name>
            <Date></Date>
            <Status></Status>
            <Periodicity></Periodicity>
            <Subscribers> | <Attendies>
                <Count></Count>
                <UserList>...</UserList>
            </Subscribers> | </Attendies>
            <Place></Place>
        </EventListItem>
        ...
        <NewEventButton></NewEventddButton> {6.1}
    </EventList>
```

#### Event (DESCRIPTION+CREATE): {6,7 управление событиями}

```
    <EventData> # полная информация о событии
        <EditButton></EditButton>
        <Description> [ EditonJS.io ] </Description> {6.4}
        <Periodicity></Periodicity> {6.2}
        <Place></Place>
        <Date></Date>
        <Map></Map> {6.3}

        <Schedule></Schedule> 7.2, 7.3 ??
        <ParticipantsList></ParticipantsList> 7.1 ??
    </EventData>
```

#### API

https://github.com/saniok017/Server/wiki/Random-Cofee-API

`adminLogin(userName, password)`

- { POST /api/auth/admin }
- { GET /api/auth/admin } ??

`getAllUsers()` # много информации??

- { GET /api/users/ }

`getUserInfo(userId)`

- { GET /api/users/{user_telegram_ID} }

`setUserGroup(userId, groupId)`

- { PUT /api/users/{user_telegram_ID}/{department_id} }

`banUser(userId, banType, banTime?)`

- { TODO }

`getGroupsList()`

- { GET /api/departments/ }

`createGroup(groupName)`

- { TODO }

`deleteGroup(groupId)` ??

- { TODO }

`getUserActivities(userId)` # log, fields with dates:

- :subscribedEventsIds
- :attendedEventsIds
- :banId

- { TODO }

`getAllEvents()`

- { GET /api/events/ }

`createEvent(*fields)`

- { TODO }

`updateEvent(eventId, *fields)`

- { TODO }

`getEventInfo(eventId)`

- { GET /api/events/{event_id} }

#### API другие:

- Maps: Google, Yandex, OpenMaps, OpenStreetMap ??
- EditonJS.io — разобраться

#### СТРУКТУРА ПРОЕКТА:

??

#### СТЕК ТЕХНОЛОГИЙ:

- framework: react
- data fetching: axios ??
- state management: ??
- routing: ??
- css: ??
