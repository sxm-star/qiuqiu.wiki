1.理解Rest和 Restful的区别
  rest的是一种设计风格，一种思想，不是一种标准，通常基于使用HTTP,URL,和XML，JSON这些现有的广泛流行的协议和标准。
  restful是一种常见的REST的应用，遵守了rest风格的web服务，面向资源的架构。

2.REST架构原则
 2.1原则：  网络上所有事物都可被抽象为资源；
                   每个资源都有唯一的资源标识符；
                   所有的操作都是无状态的（只需处理request,从而更容易释放资源，让服务器充分利用pool技术提高稳定性和性能）。
3. 资源操作对比
3.1之前的操作：
       http://www.sxwvc.com/user/getUserInfoById?id=20093    GET  用户id查询用户数据
       http://www.sxwvc.com/user/save       POST    新增用户
       http://www.sxwvc.com/user/update    POST    修改用户
       http://www.sxwvc.com/user/delete     GET/POST  删除用户信息
  3.2 RestFul用法：
        http://www.sxwvc.com/user/20093   GET  用户id查询用户数据
       http://www.sxwvc.com/user               POST    新增用户
       http://www.sxwvc.com/user               PUT    修改用户
       http://www.sxwvc.com/user               DELETE  删除用户信息
        
4. REST接口定义
  4.1幂等性：
      对同一REST接口的多次访问，得到的资源状态是相同的。
   4.2安全性：
      对该REST 接口访问，不会使服务器端资源的状态发生改变
   4.3 基于HTTP协议的rest接口定义
       http方法               资源操作               幂等              安全
       GET                     SELECT                 是                是
       POST                    INSERT                 否                否
       PUT                     UPDATE                 是                否
       DELETE                  DELETE                 是                否

    4.4设计规范
         4.4.1 请求规范
URL的组成
              －网络协议（http、https）
              －服务器地址
              －接口资源
              －参数列表
URL定义限定
            －不要使用大写字母
            －使用中线 - 代替下划线_
            －参数列表应被encode过
          4.4.2响应设计
   Content body仅仅用来传输数据。
数据要做到拿来就可用的原则，不需要“拆箱”的过程。
用来描述数据或者请求的元数据放Header中，例如X-Result-Fields  
             
      4.5 响应示例
                 错误的做法
                 全部在响应体
                ｛
                          “status”:“200”，
                          “data”:{
                               “item_id”:2344,
                               “item_name”:”sports"
                          }
                   ｝

                  restful的正确设计做法
                 Response Headers:
                       Status:200
                 Response  Body:
                 {
                         “item_id”:2344,
                         “item_name”:”sports"
                }

5.项目springMVC实现restful服务
       5.1springMVC 原生态的支持了REST风格的架构设计，所涉及到的注解比如：@RequestMapping,@PathVariable,@RespongseBody等。

       5.2代码示例规范：
         @RequestMapping(value = “/user/{id}", method = RequestMethod.GET)
    public ResponseEntity<User> queryUserById(@PathVariable("id") Long id) {
        try {
            User user = this.userService.queryUserById(id);
            if (null == user) {
                // 资源不存在 404
                return ResponseEntity.status(HttpStatus.NOT_FOUND).body(null);
            }
            // 资源存在 200
            return ResponseEntity.status(HttpStatus.OK).body(user);
        } catch (Exception e) {
            e.printStackTrace();
        }
        // 500
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(null);
    }
