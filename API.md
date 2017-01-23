# API 使用说明
写在前面：所有测试url前面要加 http://0.0.0.0:5000/api/v1_1 才构成完整的路由； 
用 postman 进行测试时，post 传递的参数是放在 body 以及 headers 里的，注意仔细查找位置，就在 url 栏的下方;
json 用双引号否则会出错。
##用户注册
流程： 前端获得用户将要用于注册的手机号码，调用并传递参数给`/client/register-step-1`，这个api会调用容联云，发送验证码到用户手机；
前端获得用户输入的验证码，调用并传参给 `/client/register-step-2` ，成功会返回 code=1；用户继续输入密码和个人信息，相继调用3和4.
### POST /client/register-step-1
```
body = {"phone_number": "158******02"}
headers = {"content-type": "application/json"}

response = {"code":1, "message": "发送成功"}
           {"code": 0, "message": "该用户已经存在,注册失败"}
           {"code": 0, "message": err_message}//err_message 
```
### POST /client/register-step-2
```
body = {"phone_number": "158******02", "validate_number": "******"}
headers = {"content-type": "application/json"}

response = {"code": 1, "message": "短信验证通过"}
           {"code": 0, "message": "验证没有通过"}
```

### POST /client/register-step-3
```
//这里后端会进行一些格式检查
POST /client/register-step-3
body = {"phone_number": "15850551102", "password": "123456", "password_confirm": "123456"}
headers = {"content-type": "application/json"}

response = {"code": 1, "message": "提交密码成功"}
           {"code": 0, "message": "密码长度不符合要求"}
           {"code": 0, "message": "密码和密码确认不一致"}
           {"code": 0, "message": "验证码没有通过"}
```           

### POST /client/register-step-4
```
body = {"phone_number": "158******02", "email": "********@***.com"}
headers = {"content-type": "application/json"}

response = {"code": 1, "message": "注册成功"} 
           {"code": 0, "message": "注册失败"}
           {"code": 0, "message": "验证码没有通过"}
``` 
##用户登录
流程：用户发送登录手机号以及密码，前端使用md5，将密码与随机数、时间戳连在一起加密按16进制输出，发送登录手机号、加密后的密文以及所用的随机数和时间戳，后端使用同样方法加密数据库里对应的用户的密码并比对，符合则会返回前端一个密钥 token；以后的访问持有 token 即可。
### POST /client/login
```
//調用此api登錄用戶，發送手機號和token
body = {"phone_number": phone_number,
           "encryption_str": encryption_str,
           "random_str": random_str,
           "time_stamp": time_stamp}
headers = {"content-type": "application/json"}
// 這裏是前端對明文的密碼進行處理的方式，與後端約定好
// random_str //隨機數
// time_stamp = str(int(time.time())) //時間戳
// s = hashlib.sha256()
// s.update(password)
// s.update(random_str)
// s.update(time_stamp)
// encryption_str = s.hexdigest() //用sha256方法加密的密碼，後端會做同樣的加密驗證 

response = {"code": 0, "message": "没有此用户"}
           {"code": 0, "message": "密码错误"}
           {"code": 1, "message": "成功登录", "email": "********@***.com", "token": "************"}
```   
  
##用户提交表单
流程：前端将用户填好的表单信息传递给后端，并携带 token 信息；这里如果用户上传了图片，前端还必须先调用`/get-multi-qiniu-token`获得图片在七牛云上的 api 的 token，然后利用此 token 将图片上传给七牛云，七牛云会返回图片的存储的url，然后将此 url 和订单其他消息一起传给后端；

### POST /client/forms/post
```
body = {"campus": campus, 
        "machine_model": machine_model, 
        "OS": OS 
        "description": description 
        "pictures": pictures 
}
headers = {"content-type": "application/json", "token": "***********"}
response = {'code': 0, 'message': '提交不成功'}
           {'code': 1, 'message': '提交成功'}
```
####POST /get-multi-qiniu-token
```
body = {'count': 1} // 我要上传一张图片，所以需要后端给我一个七牛云 token
``` 
