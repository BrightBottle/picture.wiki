//Certificate
package com.huawei.project;

/**
 * 身份证
 * @author zWX581388
 *
 */
public class Certificate {

	int ID;

public Certificate(int ID) {
	this.ID=ID;
}

//重写equals，当Person的ID一样时即认为是同一个人，返回true
@Override
public boolean equals(Object anObject){
    if(anObject instanceof Certificate){
           Certificate temp = (Certificate)anObject;
           return this.ID == temp.ID;
    }
    return false;
}

//重写hashCode
@Override
public int hashCode() {
	return ID;
}
	
	
	
}

//Car
package com.huawei.project;

/**
 * 车
 * @author zWX581388
 *
 */
public class Car {

	public String ID;
	public int cost;
	public String color;
	public Person owner;
	
	
	public Person getOwner() {
		return owner;
	}
	//修改车主
	public void setOwner(Person owner) {
		this.owner = owner;
	}

	//构造含参函数，用于初始化
	public Car(String iD, int cost, String color, Person owner) {
		super();
		ID = iD;
		this.cost = cost;
		this.color = color;
		this.owner = owner;
	}

	public Car() {
		super();
	}

	@Override
	public String toString() {
		return "Car [车牌号=" + ID + ", 车辆价格=" + cost + ", 颜色=" + color + ", 车主=" + owner + "]";
	}

	@Override
	public boolean equals(Object arg0) {
		
		if(arg0 instanceof Car) {
			Car temp = (Car)arg0;
			return this.ID==temp.ID;
		}
		return false;
	}

}

//Person
package com.huawei.project;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

/**
 * 人
 * @author zWX581388
 *
 */
public class Person {

	public Certificate code;//身份证对象
	public String name;
	public int cash;//现金
	
	//构建一个集合用于存放个人名下的汽车
	public List<Car> carlist = new ArrayList<Car>();

	//含参构造函数
	public Person(Certificate code, String name, int cash) {
		super();
		this.code = code;
		this.name = name;
		this.cash = cash;
	}
	
	//买车
	public boolean buycar(Car car) {
		return carlist.add(car);
		}
	
	//卖车
	public boolean sellcar(Person p) {
		
		List<Car> temp = this.carlist;
		Iterator<Car> it = temp.iterator();
		Car car = new Car();
		while(it.hasNext()) {
			car = it.next();
			  this.cash = this.cash + car.cost;
              p.cash = p.cash - car.cost;
			car.setOwner(p);
		}
		p.carlist.addAll(temp);
		this.carlist.clear();
		return this.carlist.isEmpty();
	}
	
	 public boolean buyCar(Car car,Person p){
         if(p.carlist.contains(car)){
                this.carlist.add(car);  //自动查找卖车的人p是否有买主想要买的车car，如果有就买,并返回true ,否则返回false
                cash = cash - car.cost;
                p.carlist.remove(car);
                p.cash = p.cash + car.cost;
                car.owner = this;
                return true;
         }
         return false;
  }

	//该方法用于将初始化完毕的Car对象存到车主对象的carlist下
	 public void addCar(Car car){
         carlist.add(car);    //把某辆车送给方法的调用者。
         car.owner = this;
  }
	 
	//该方法可以打印出调用对象的所有信息。
	 public String toString(){
         System.out.println("姓名：" + name);  //得到人的信息
         System.out.println("身份证号：" + code.ID);
         System.out.println("现金：" + cash);
         System.out.println("拥有车辆：");
         Iterator<Car> it = carlist.iterator();
         while(it.hasNext()){
                Car temp = (Car)it.next();
                System.out.println(temp.ID + " " + temp.color);
         }
         System.out.println("-----------------------");
         return "----end----";
  }
}

//Market
package com.huawei.project;

import java.util.*;

/**
 * 交易市场
 * @author zWX581388
 *
 */
public class Market {

	public static void main(String[] args) {
        
     HashMap<Certificate,Person> people = new HashMap<Certificate,Person>(); //存放车主的信息
     HashSet<Car> carset = new HashSet<Car>();   //存放市场上车辆信息
    
        //初始化人员和车辆信息
   Person Bob = new Person(new Certificate(310),"Bob",30000);  //一个叫Bob的人：身份证：310　　现金：30000。
   Car car001 = new Car("001",50000,"red",Bob); //有一辆车子：ID:001,红色，价格：50000的车子
   Bob.addCar(car001);

   Person Tom = new Person(new Certificate(210),"Tom",70000);  //一个叫Tom的人：身份证：210　　现金：70000。
   Car car003 = new Car("003",25000,"white",Tom); //有一辆车子：ID:003,白色，价格：25000的车子
   Tom.addCar(car003);
  
   Person King = new Person(new Certificate(245),"King",60000);  //一个叫King的人：身份证：245　　现金：60000。
   Car car005 = new Car("005",18000,"white",King); //有一辆车子：ID:005,白色，价格：18000的车子
   King.addCar(car005);
   Car car045 = new Car("045",58000,"red",King);  //有一辆车子：ID:005,白色，价格：18000的车子
   King.addCar(car045);
  
   //将人员和车辆信息分别存入对应的HashMap和HashSet中
   people.put(Bob.code,Bob);
   people.put(Tom.code,Tom);
   people.put(King.code,King);
   carset.add(car001);
   carset.add(car003);
   carset.add(car005);
   carset.add(car045);
  
   //人员在市场进行车辆交易，该部分代码可以修改以检验各模块是否都能正确运行
   Tom.buyCar(car001, Bob);
   Bob.buyCar(car005,King);
  
   //检查交易过后的人员和车辆信息
   Person p1 = people.get(new Certificate(310));
   p1.toString();
   Person p2 = people.get(new Certificate(210));
   p2.toString();
   Person p3 = people.get(new Certificate(245));
   p3.toString();
   
   Iterator<Car> it = carset.iterator();
   while(it.hasNext()){
       Car temp = (Car)it.next();
       System.out.println(temp.ID + " " + temp.color + " " + temp.cost + " " + temp.owner.name);
       System.out.println("----------------------");
   }
	}
	}

