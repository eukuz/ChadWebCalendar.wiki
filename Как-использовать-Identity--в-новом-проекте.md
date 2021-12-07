# Для чего?
Identity используется в нашем проекте для того, чтобы авторизованному и неавторизованному пользователю показывался соответствующий контент. 
Также использование Identity обусловлено тем, что для отображения контента нужна проверка авторизации


# Использование
1. Добавить эту строчку в верхнюю часть компонента
```cs
@attribute [Authorize] 
```
2. Добавить эту строчку в блок @code
```cs
[CascadingParameter] private Task<AuthenticationState> authenticationState { get; set; }
```
3. Получить Login аккаунта там где нужно
```cs
@authenticationState.Result.User.Identity.Name
```
# Пример использования в компоненте Counter  

![Error No pic](https://github.com/eukuz/GigaChad/blob/main/ProjFiles/defowiki/AuthUsage.png)