### 认证方法

使用 **Login()** 方法认证并创建一个 Session。若登录成功，**Login()** 方法返回一个 **EAMSSession** 对象。

   ```python
   session = uestc_emas.Login(_username = '2016xxxxxxxxx', _password = 'xxxxxx')
   ```

   或者使用 **EAMSSession.Login()** 进行认证。

   ```python
   session = uestc_eams.EAMSSession()
   EAMSSession.Login(_username = '2016xxxxxxxxx', _password = 'xxxxxx')
   ```

   **EAMSSession** 将自动管理登录状态（例如会话过期后的处理），不需要对 **EAMSSession** 进行额外操作。

   若需要登出，可以使用 **EAMSSession.Logout()**。

---

### EAMSSession

**EAMSSession** 对外提供易用的状态管理，各类操作接口也将由 **EAMSSession** 实例创建。各类操作请参考 Wiki 内对应的 Page。

**EAMSSession** 对象的属性和方法，请参考 [**Reference - EAMSSession**](class-uestc_eamseamssession).
