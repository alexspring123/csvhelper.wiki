[what is csvhelper?](https://github.com/alexspring123/csvhelper/wiki/Getting-Started#what-is-csvhelper)

[csvBean](https://github.com/alexspring123/csvhelper/wiki/Getting-Started#csvbean)

[csvReader](https://github.com/alexspring123/csvhelper/wiki/Getting-Started#csvreader)

[csvWriter](https://github.com/alexspring123/csvhelper/wiki/Getting-Started#csvwriter)

[csvRW](https://github.com/alexspring123/csvhelper/wiki/Getting-Started#csvrw)

# what is csvhelper?
在我们做项目的过程中，经常需要解析csv文件或者生成csv文件

例如：我当前做的项目（B/S结构），客户习惯于使用excel编辑调整数据，然后导入到系统中，如果存在问题还可以下载导入结果的一个csv（标记哪些行导入成功，哪些行导入失败，失败原因）
这样程序员就必须要编写解析csv、生成csv的代码，其实这些与具体的业务逻辑无关；
此项目致力于解放程序员工作，将精力集中在业务部分，而不需要关心csv文件解析与csv文件生成的细节；

此项目提供了3个工具：csvReader、csvWriter和csvRW

1. csvReader：负责将csv文件转化为java对象列表，其中通过定义的标签对数据进行了简单验证（是否能为空、字符最大长度、最大最小值、字符格式等等）

2. csvWriter：根据java对象列表生成csv文件（标题来至于java类中属性的Column标签）

3. csvRW：将csv文件转化为java对象列表，同时负责将结果会写到指定的csv文件中（在原来csv文件中增加了 “结果”和“错误原因”列）
***

# csvBean
有个user.csv文件，内容如下：

>姓名,生日,年龄,身高,体重,工作岗位（现在）

>"程新文",1984-11-28,30,1.73,67.5,程序员（开发二部）

>"王浩","1985-11-28","30",1.80,77.7,程序员

编写一个与此csv文件对应的java类User.java
> public class User {

>@Column(name = "姓名", length = 10, nullable = false)private String name;

>@Column(name = "生日", nullable = false) @Pattern(value = "yyyyMMdd") private Date birthday;

>@Column(name = "年龄", nullable = true) private int age;

>@Column(name = "身高", nullable = true) private double high;

>@Column(name = "体重", nullable = true) private Double weight;

>@Column(name = "工作岗位（现在）", nullable = true) private String position;

>setter和getter省略

>}

标签说明：

@column：定义列

> 属性说明：

>name：对应csv文件的列名，默认值为空字符串

>nullable：是否允许为空，默认值false）

>needTab：生成csv文件时是否需要在字段前面增加tab键（因为如果全部是数值excel会显示为科学计数法，前面增加tab键则可以正常显示），默认值false

>length：字符最大长度，默认值255，仅对String类型的属性有效

>precision：数值的总长度，默认值19，仅对数值类型属性有效

>scale：数值的小数位数，默认值4，仅对数值类型属性有效

@Max：对应列最大值，仅对数值类型属性有效

>属性说明：

>value：最大值，默认值0

>allowEqual：是否允许等于最大值，默认值false

@Min：对应列最小值，仅对数值类型属性有效

>属性说明：

>value：最小值，默认值0

>allowEqual：是否允许等于最小值，默认值false

@Pattern：对应列的字符正则式，对于String、Date类型属性有效

>属性说明：

>value：正则表达式，默认值为空字符串

>description：对于正则式的描述信息，默认值为空字符串

***

# csvhReader

文件较小，一次处理所有行的场景

>CsvReader<User> reader = new CsvReader("d:/test/user.csv", User.class);

>try{

>  List<User> list = reader.getAllBeans();

>} finally {

>   reader.close();

>}


文件较大，分批处理的场景

>CsvReader<User> reader = new CsvReader("d:/test/user.csv", User.class);

>try{

>  while(reader.hasMore()) {

>    List<User> list = reader.getBeans(50);
     
>    //业务代码

>  }

>} finally {

>   reader.close();

>}

返回的User数量与csv文件记录行一致（不包括标题行）

如果user.isValid()==false，表示此行验证失败，失败信息从getErrorMsg()中取得

***

# csvWriter

>CsvWriter writer = new CsvWriter("f:/user.csv", User.class); 

>writer.start();

>List<User> userList = new ArrayList<User>();

>//构造user对象并加入userList列表中，此处user可以是自己手工构造，也可以通过csvReader读出来的对象 

>writer.append(userList);

>writer.end(); 

***

# csvRW

csvRW设计用来在验证失败时，希望原样输出原始文件并追加处理结果的场景

通过csvRW的getAllBeans或getBeans方法取得的对象，可以通过调用其getContent()方法取得原始文件的行内容

在调用csvRW的writerBeans方法时，内部是将每个csvBean对象的getContent()内容输出到文件（注意，此处与CsvWriter的实现不同）

文件较小，一次处理所有行的场景

>CsvRW<User> rw = new CsvRW("d:/test/user.csv", "d:/test/user_bak.csv", User.class);

>try{

>  List<User> list = rw.getAllBeans();

>  //增加业务代码，可以通过user.setResult方法来修改对象的处理结果，处理信息可以通过addMessage进行追加

>  rw.writerBeans(list);

>} finally {

>   rw.close();

>}

文件较大，分批处理的场景

>CsvRW<User> rw = new CsvRW("d:/test/user.csv", "d:/test/user_bak.csv", User.class);

>try{

>  while(reader.hasMore()) {

>    List<User> list = rw.getBeans(50);
     
>    //增加业务代码，可以通过user.setResult方法来修改对象的处理结果，处理信息可以通过addMessage进行追加

>    rw.writerBeans(list);

>  }

>} finally {

>   rw.close();

>}