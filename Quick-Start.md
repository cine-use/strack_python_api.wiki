# 开始使用

> 本文档针对的受众是流程开发者。我们假设用户已基本掌握“python”编程，有能力借助Python语言独立开发软件或CG App插件。

Strack Python API是一套为开发者定制的Python模块包。借助Strack Python API，开发者们可以轻松地在Python程序中读取、访问、操作Strack。下面我们将以满足常见的使用需求为线索，详细介绍Strack Python API的使用，来帮助开发者快速入门。

> 在开始使用**Strack Python API**之前，你需要确保已正确安装了相应的包，并配置了开发环境。具体方法请参阅[此文档]()。

# 用户验证

Strack API通过用户验证信息管理API访问权限。在API使用中，你需要提供服务器地址和用户验证信息来初始化`Strack`对象。该对象所携带的方法以及对数据的访问权限与所提供用户在Strack Web App中所具备的访问权限一致。

## 初始化 Strack对象

通过以下代码初始化`Strack`对象。
```python
from strack_api import Strack 

st = Strack(base_url="http://strack.cineuse.com",
            login="strack_test",
            api_key="0924761d-a2dc-416f-afa6-3eb60ce6dcee")
```
以上示例代码中，实例化命令需要传入三个参数：
- `base_url` 指Strack Web App服务的网络地址
- `login` 指用户的登录名称
- `api_key` 指每个用户唯一识别码，你可以在Strack Web App的My Account页面下找到它，如下图所示  
  ![](http://ome7yw3kc.bkt.clouddn.com/api_token.png)

# Strack对象

`Strack`对象可以被理解为访问Strack的入口。在Python环境下对Strack进行的所有的操作都要借助这个对象来实现。

`Strack`对象拥有一系列属性与方法，你可能会在开发中遇到它们。下表列举了一些常用的属性和方法。

| Attribute | Description |
| :-------- | :---------- |
| login | 获取当前登录名 |
| sign_code | 获取当前签名码 |
| unique_code | 获取当前唯一验证码 |
| entities | 列出所有可用的实体列表|

> sign_code是用户验证成功后系统自动分配的身份识别码，Strack Python API的所有命令都需要通过此识别码与系统通讯。此身份识别码，每10分钟将会自动过期，自动过期后Strack Python API将会自动重连，除非在此过程中用户信息被修改，否则开发者无需进行任何操作。

# 访问Strack数据

利用Strack API，开发者可以方便地对Strack系统中的数据进行操作。在本文档中，我们将针对数据进行操作的命令统称为实体操作命令。实体操作命令并非只包含“Create”， “Delete”， “Update”，“Select”几种常见的方法，它还包括“Summarize”，“Upload”，“Download”等命令。

## entity对象

Strack管理着大量的实体(entity)数据，虽然大部分实体具备较大的共性，但仍存在不同的实体适用不同的命令的情况。

为了方便开发者调用正确的方法，我们将方法分别封装在不同的实体类型下。你可以通过以下代码列举出所有可用的实体：

```python
>>> st.entities
[u'status', u'project', u'task', u'shot', u'projectExt', u'preProduction', u'onset', u'asset', u'userWorkexp', u'episodes', u'onsetAtt', u'user', u'template', u'sequences', u'department', u'userSkill', u'userDetails', u'userEducation', u'avatar']
```

## 调用实体方法

然后通过这样的语法调用实体下的方法：

```
{StrackObject}.{Entity}.{Method}()
```
如：
```python
>>> st.user.find()
{u'user_login': u'strack_admin', u'first_name': u'strack', u'last_name': u'admin', u'user_id': 1, u'nickname': None}
```

## 列举可用方法

以下命令可以帮助你列举一个实体下的所有可用方法：

```python
>>> st.user.methods
[u'create', u'revive', u'remove', u'update', u'find', u'select']
```

## 获取帮助

当你想获取某一方法的帮助时，可使用python原生的`help()`函数来获取帮助信息，如：

```python
>>> print help(st.user.select)
Method user.select
	get all matched entity with given fields 
Arguments:
	 arg_name             type                 is_requisite        
----------------------------------------------------------------
	 filters              dict                 False               
	 fields               dict                 False               
	 order                dict                 False               
	 limit                int                  False               
	 page                 dict                 False        
```

## 列举可用字段

在使用Strack Python API的过程中，有些命令需要涉及字段处理。而这些处理字段的命令往往也是在生产环境下最常用的。如何列举特定实体的可用字段呢？

Strack Python API提供了`fields`属性来获取这些字段，你可通过以下的代码来列举可用字段名：
```python
>>> st.user.fields
[u'user_id', u'user_login', u'first_name', u'last_name', u'nickname', u'user_email', u'user_status', u'last_visit', u'created']
```

> 为了节约资源，数据库中的字段名有时被设计得非常简短，不适合开发者阅读。因此我们在Strack Python API中设计了一个**字段映射**模块来自动完成字段名的转译。上述获取可用字段列表的方法将自动处理返回字段名为便于用户阅读的**用户字段名**。同样的，在调用需要输入字段名的方法时，用户也仅需使用用户字段名作为参数。因此在实际使用中，Strack Python API的用户无需了解任何数据库字段的信息。

# 创建

使用`create`命令可以创建数据，以下是一个创建*asset*的案例。

```python
>>> new_asset = st.asset.create(data={"name": "hero", "project_id": project.get("id")})
>>> print new_asset
{u'status_id': 1, u'item_name': u'hero', u'created': u'2017-04-24', u'p_id': 1, u'created_by': 244, u'status_name': u'Not started', u'item_id': u'1370', u'type': 40, u'isreport': 10}
```

使用help命令获取更多信息。

# 查询

查询方法分为`find`和`select`两个命令，它们共享大部分参数。find命令会返回符合条件的第一个匹配结果，而select命令则会返回所有符合条件的匹配结果。

## find

以下是find的一个使用案例，这句代码用于查询一个*user_login*字段为*aaron*的*user*对象，并返回它的*id*、*last_vist*以及*avatar.path*字段的内容。

```python
>>> print st.user.find(filters="user_login=aaron", fields=["last_visit", "avatar.path"])
{u'user_id': 244, u'avatar': {u'avatar_id': 37, u'user_id': 244, u'path': u'/Uploads/avatars/95cf29af1492323363.jpg'}, u'last_visit': 1493029642}
```

## select

以下是select的使用案例，这句代码用于查询*assignee*为*me*用户的所有*task*，你可以接着上句案例运行它。

```python
>>> print st.task.select(filters="assignee = %s" % me.get("user_id"))
[{'status': 10, u'a_version': u'V001', u'c_version': u'V001', 'name': u'Animation', u'task_id': 458, u'due_date': u'2016-11-03', u'd_version': u'V001', u'sub_date': u'2016-10-24', u'p_id': 53, u'assignee': {u'user_id': 244, u'user_name': u'XuAaron'}, u'step': 16, u'status_name': u'Dailies', u'item_id': 1079}, {'status': 2, u'a_version': u'V001', u'c_version': u'V001', 'name': u'Animation', u'task_id': 460, u'due_date': u'2016-11-04', u'd_version': u'V001', u'sub_date': u'2016-11-03', u'p_id': 53, u'assignee': {u'user_id': 244, u'user_name': u'XuAaron'}, u'step': 16, u'status_name': u'Normal', u'item_id': 1080}]

```

### 外联查询
你可能已经注意到了，在find方法的案例中，`fields`参数内包含一个`{entity}.{fields}`结构的字段名*avatar.path*。事实上，这个字段并非*user*表中的实际字段，而是一个外联字段。

你可以使用以下命令列举出当前实体下可以被联表查询的实体类型：

```python
>>> print st.user.relations
[u'userWorkexp', u'avatar', u'department', u'userSkill', u'userDetails', u'userEducation']
```

上述代码帮助我们获取了*user*实体中可以联表查询的所有实体。此时，我们即可将这些实体名称填入`find`或`select`方法的`fields`参数内，作为期望联表查询的返回内容。同样的，你还可以使用`{entity}.{field}`这样的结构来查询关联实体的固定字段。如：

```python
>>> print st.user.find(filters="user_login=aaron", fields=["name", "department", "avatar.path"])
{u'user_id': 244, 'name': u'aaron', u'department': {u'dept_id': 1, u'scope_id': 1, 'name': u'Composting'}, u'avatar': {u'avatar_id': 37, u'user_id': 244, u'path': u'/Uploads/avatars/95cf29af1492323363.jpg'}, u'dept_id': 1}
```
在这个案例中，`fields`参数下*name*为`user`的原生参数，而*department*为一个外联实体，*avatar.path*则为一个`{外联实体}.{字段}`结构。

## summarize

## 过滤语法


# 编辑

使用`update`方法可以编辑更新数据，以下代码演示了如何更新一个*project*的截止时间。

```python
print st.project.update(id=1, fields={"due_date": "2017-4-19"})
```

你可以根据需要编辑任何你需要的字段。

# 上传与下载

## upload

## download