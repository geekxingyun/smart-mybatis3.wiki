Welcome to the SmartMybatis3 wiki!

Quickly Start:

step one:

added the two jar package SmartMybatis3-1.1.0.jar and dom4j-1.6.1.jar to your project .

step two:

Create an entity class with Bean,it must end with bean，like CustomerBean.

step three:

Create a IDao Interface,like this：

public interface CustomerIDao {

void addCustomer(CustomerBean customerBean);

void deleteCustomerById(Long customerId);

CustomerBean updateCustomer(CustomerBean customerBean);
}

Tips: your method must be start with add* delete* update* .

Step four:

create a main method to call the method,like this:

public class Test {
	public static void main(String[] args) throws IOException {
		// TODO Auto-generated method stub	
		SmartMybatis3Utils.autoCreateMyBatis3MapperFile(CustomerBean.class,CustomerIDao.class,"t_customer","customerId");	
	}
}

Execute Result: you will auto create a CustomerMapper.xml file,it is only included three method,add* ,delete*, update*.

