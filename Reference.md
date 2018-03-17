### 参考文档 （Reference）

Reference 用于开发时查阅相关细节。使用方法建议查看 Wiki 中相关章节。

---

### 目录

- 认证
  - [EAMSSession](#class-uestc_eamseamssession)
  - Login
- 选课接口
  - [EAMSElectCourseSession](#class-uestc_eamseamselectcoursesession)
  - ElectCoursePlatform

---

### class uestc_eams.EAMSSession()

教务系统 Session，提供基本的登陆、登出和其他的接口。

- **Login**(*_username*, *_password*)

  登陆 UESTC 教务系统。*_username* 为用户名，*_password* 为教务系统密码。

  认证成功返回 **True**，后则返回 **False**。

  ​

- **Logout**()

  登出教务系统。

  ​


- （弃用）**IsAuthResponse**(*_response*)

  检查 *_response* 是否是认证请求。返回 Boolean 值。

  ​

- **Authenticate**()

  重新认证。

  认证成功返回 **True**，后则返回 **False**。

  ​



- **TryRequestOp**(*_url*, *_wrapped_op*, ...)

  *requests* 库中 HTTP 请求方法的封装。用于请求教务系统后端，TryRequestOp 自动处理了在请求时可能出现的认证、Cookies 相关问题，外部过程无需关心，若这些问题无法被解决，会抛出异常。

  *_url* 指定了请求的 URL。 *_wrapped_op* 指定了请求的 HTTP 方法。目前只支持 GET 方法和 POST 方法，各对应的值为 **uestc_eams.base.WrappedGet** 和 **uestc_eams.base.WrappedPost**

  其余的参数将会传入 **requests** 库中相关的 HTTP 请求方法。这些参数请参考 **requests** 库的文档。

  ​

- **Refresh**()

  刷新接口状态。用于同步教务系统接口的状态变化。

  Refresh 被调用后，所有接口会重新生成。

  

- **Reset**()

  初始化 Session 对象。

  ​

- **Logined**

  **bool** 类型变量。表示是否已经成功登陆。

  ​

- **ElectCourse**

  [**EAMSElectCourseSession**](#class-uestc_eamseamselectcoursesession) 接口对象。包含各类选课平台的操作接口。请参考 EAMSElectCourseSession 相关内容。


---

### class uestc_eams.elect_course.EAMSElectCourseSession(_cookiejar_ref_list, _session)

包含选课平台基础信息，由 **EAMSSession** 创建。

- **Opened**

  **bool** 变量。表示选课平台是否开启。


- **Platform**

  **dict** 对象。平台名称和对应接口的映射。接口是 [**ElectCoursePlatform**](#class-uestc_eamseamselectcoursesession) 实例。


---

### uestc_eams.Login(*_username*, *_password*)

登陆教务系统。*_username* 指定用户名，*_password* 指定密码。  

若登陆成功，返回 EAMSSession 对象实例，否则返回 None。

---
### class uestc_eams.elect_course.EAMSElectCourseSession.ElectCoursePlatform(*_name*, *_url*, *_session*)

选课平台接口。

- **Counts**

**dict** 对象。存储了课程ID对应的课程容量。
