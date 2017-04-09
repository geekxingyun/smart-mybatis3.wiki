Welcome to the SmartMybatis3 wiki!

> Write less code to generate a lot of code,Make Mybatis3 become more Smarter and more intelligent.

# Quickly Start:

## step one:

added SmartMybatis3-1.1.1.jar and dom4j-1.6.1.jar to your project .

##  step two:

Create an entity class end with bean，like this.

`public class CustomerBean implements Serializable{`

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

Tips：
it must be end with Bean
***
## step three：

call method

if you want to create a IDao interface,please do this:

`    //auto create a IDao file`
    `SmartConstant smartConstant=new SmartConstant();`

    `smartConstant.smartModelObject=CustomerBean.class;`

    `smartConstant.IDaoPackageName="test.IDao";`

    `smartConstant.showConsoleSwitch=true;//default is true`

    `smartConstant.showFileSwitch=true;//default is true`

    `SmartMybatis3.autoCreateObjectIDao(smartConstant);`

if you want to create a IService file,please do this:

` //auto create a IService file`

    `SmartConstant smartConstant0=new SmartConstant();`

    `smartConstant0.smartModelObject=CustomerBean.class;`

    `smartConstant0.ISERVICE_PACKAGE_NAME="test.IService";`

    `smartConstant0.showConsoleSwitch=true;//default is true`

    `smartConstant0.showFileSwitch=true;//default is true`

    `SmartMybatis3.autoCreateObjectIService(smartConstant0);`


if you want to create a *Mapper.xml,please do this:

` //auto create *Mapper.xml`

    `SmartConstant smartConstant3=new SmartConstant();`

    `smartConstant3.smartModelObject=CustomerBean.class;`

    `smartConstant3.smartIDaoObject=CustomerIDao.class;`

    `smartConstant3.t_table_name="t_customer";`

    `smartConstant3.primarykeyName="customerId";`

    `smartConstant3.showConsoleSwitch=true;//default is true`

    `smartConstant3.showFileSwitch=true;//default is true`

    `SmartMybatis3.autoCreateMyBatis3MapperFile(smartConstant3);	`

if you want to create a table ,plase do this:

`    //auto create create table SQL Statement`

    `SmartConstant smartConstant4=new SmartConstant();`

    `smartConstant4.smartModelObject=CustomerBean.class;`

    `smartConstant4.t_table_name="t_customer";//table name`

    `smartConstant4.primarykeyName="customerId";//primary key name`

    `smartConstant4.showConsoleSwitch=true;//default is true,switch display on Console or  not display`

    `smartConstant4.showFileSwitch=true;//default is true,switch display in a  File or  not display`

    `SmartMybatis3.autoCreatTableSQL(smartConstant4);`


