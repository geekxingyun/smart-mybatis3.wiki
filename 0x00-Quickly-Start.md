Welcome to the SmartMybatis3 wiki!

**Quickly Start:**

# step one:

added the two jar package SmartMybatis3-1.1.0.jar and dom4j-1.6.1.jar to your project .

# step two:

Create an entity class with Bean,it must end with bean，like CustomerBean.


`public class CustomerBean implements Serializable{`

	`/**`
	 `* `
	 `*/`
	`private static final long serialVersionUID = -6894246401229699827L;`
	`public Long customerId;// 用户Id required auto Create`
	`public String customerAccount;// 用户名 用户帐号 手机号 required`
	`public String customerPassword;// 用户密码 required`
	`public String customerNikeName;// 用户昵称`
	`public String customerToken;// 验证身份Token 由账号和随机数MD5加密生成`
	`public String customerPhoto;// 用户头像`
	`public Integer customerSex;// 用户性别 0 保密 1 男 2女`
	`public Long customerScore;// 用户积分`
	`public Long customerLevelId;// 用户级别Id`
	`public String customerRealName;// 用户真实姓名`
	`public Integer customerAge;// 用户年龄`
	`public Long customerRegisterTime;// 用户注册时间 auto create`
	
`}`
`

step three:

Create a IDao Interface,like this：

`
`public interface CustomerIDao {`

`void addCustomer(CustomerBean customerBean);`

`void deleteCustomerById(Long customerId);`

`CustomerBean updateCustomer(CustomerBean customerBean);`
`}`

Tips: your method must be start with add* delete* update* .

Step four:

create a main method to call the method,like this:

`
`public class Test {`
	`public static void main(String[] args) throws IOException {`
		`// TODO Auto-generated method stub	`
		`SmartMybatis3Utils.autoCreateMyBatis3MapperFile(CustomerBean.class,CustomerIDao.class,"t_customer","customerId");	`
	`}`
`}`

`

Execute Result: you will auto create a CustomerMapper.xml file,it is only included three method,add* ,delete*, update*.

`
> <?xml version="1.0" encoding="UTF-8"?>
> <!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

> <mapper namespace="test.IDao.CustomerIDao">
>   <resultMap type="test.model.CustomerBean" id="customerBeanResultListMap">
>     <id property="customerId" column="customerId"/>
>     <result property="customerAccount" column="customerAccount"/>
>     <result property="customerPassword" column="customerPassword"/>
>     <result property="customerNikeName" column="customerNikeName"/>
>     <result property="customerToken" column="customerToken"/>
>     <result property="customerPhoto" column="customerPhoto"/>
>     <result property="customerSex" column="customerSex"/>
>     <result property="customerScore" column="customerScore"/>
>     <result property="customerLevelId" column="customerLevelId"/>
>     <result property="customerRealName" column="customerRealName"/>
>     <result property="customerAge" column="customerAge"/>
>     <result property="customerRegisterTime" column="customerRegisterTime"/>
>   </resultMap>
>   <delete id="deleteCustomerById" parameterType="Long">DELETE FROM t_customer WHERE customerId=#{customerId}</delete>
>   <update id="updateCustomer" parameterType="test.model.CustomerBean">UPDATE t_customer 
>     <set>
>       <if test="customerAccount!=null">customerAccount=#{customerAccount},</if>
>       <if test="customerPassword!=null">customerPassword=#{customerPassword},</if>
>       <if test="customerNikeName!=null">customerNikeName=#{customerNikeName},</if>
>       <if test="customerToken!=null">customerToken=#{customerToken},</if>
>       <if test="customerPhoto!=null">customerPhoto=#{customerPhoto},</if>
>       <if test="customerSex!=null">customerSex=#{customerSex},</if>
>       <if test="customerScore!=null">customerScore=#{customerScore},</if>
>       <if test="customerLevelId!=null">customerLevelId=#{customerLevelId},</if>
>       <if test="customerRealName!=null">customerRealName=#{customerRealName},</if>
>       <if test="customerAge!=null">customerAge=#{customerAge},</if>
>       <if test="customerRegisterTime!=null">customerRegisterTime=#{customerRegisterTime}</if>
>     </set> WHERE customerId=#{customerId}
>   </update>
> </mapper>
`
