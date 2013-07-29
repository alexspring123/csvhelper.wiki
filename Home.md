在我们做项目的过程中，经常需要解析csv文件或者生成csv文件

例如：我当前做的项目（B/S结构），客户习惯于使用excel编辑调整数据，然后导入到系统中，如果存在问题还可以下载导入结果的一个csv（标记那些行导入成功，哪些行导入失败，失败原因）
这样程序员就必须要编写解析csv、生成csv的代码，其实这些与具体的业务逻辑无关；
为了将程序员的精力集中在业务部分，而不需要关心csv文件解析与csv文件生成的细节，我创建了此项目来解决此问题；

此项目提供了两个工具：csvReader和csvWriter

1. csvReader：负责将csv文件转化为java对象列表，其中对数据进行了简单验证（是否能为空、字符最大长度、最大最小值、字符格式等等）

2. csvWriter：根据java对象列表生成csv文件

***

# 使用方法：
为了方便大家理解，此处以具体例子讲解；
我们假设现在有个user.csv文件，内容如下：

姓名,生日,年龄,身高,体重,工作岗位（现在）

"程新文",1984-11-28,30,1.73,67.5,程序员（开发二部）

"王浩","1985-11-28","30",1.80,77.7,程序员

## 步骤1、 创建与csv对应的java对象，类名随意，必须继承自com.alex.fileparse.csv.CsvBean
在java对象的属性上增加标签（目前支持的标签有：@Column、@Max、@Min、@Pattern）

@Column(name = "姓名", length = 10, nullable = false)
private String column1;

@Column(name = "生日", nullable = false)
@Pattern(value = "yyyyMMdd")
private Date column2;

@Column(name = "年龄", nullable = true)
private int column3;

@Column(name = "身高", nullable = true)
private double column4;

@Column(name = "体重", nullable = true)
private Double column5;

@Column(name = "工作岗位（现在）", nullable = true)
private String column6;

标签说明：

@column：定义列

属性name（默认值“”）对应csv列明，nullable（默认值false）表示是否能为空，needTab（默认值false）表示生成csv是否需要在前面增加tab键（因为如果全部是数值excel会显示为科学计数法，前面增加tab键则可以正常显示），length最大长度（默认值255），precision（默认值19）数值的总长度，scale（默认值4）数值的小数位数

@Max：对应列最大值

value（默认值0）最大值，allowEqual（默认值false）表示是否可以等于最大值

@Min：对应列最小值

value（默认值0）最小值，allowEqual（默认值false）表示是否可以等于最小值

@Pattern：对应列的字符正则式

value（默认值“”）正则式，description（默认值“”）描述

## 步骤2、调用csvReader.getBeans取得解析等到的java对象列表
创建CsvReader，需要提供文件路径，java类

CsvReader reader = new CsvReader(url.getPath() + FILE_NAME, TestObject.class);

调用getBeans方法取得解析后的TestObject，支持分批解析，其中参数等于0表示一次全部解析出来，如果大于0，表示每次解析多少条

List<TestObject> list = reader.getBeans(0);

返回的列表一定与csv文件记录行一致（去掉title行）
如果TestObject.isValid()==false，表示此行验证失败，失败信息从getErrorMsg()中取得

## 根据javabean生成csv文件
CsvWriter writer = new CsvWriter("f:/111.csv", CSVAgentOrder.class); 

writer.start();  

writer.append(list);// list为继承自com.alex.fileparse.csv.CsvBean的类 

writer.end(); 

# 典型用法
        CsvReader reader = new CsvReader("f:/agentorder_直营.csv", CSVAgentOrder.class);

        CsvWriter writer = new CsvWriter("f:/111.csv", CSVAgentOrder.class);

        writer.start();

        List<CSVAgentOrder> list = reader.getBeans(50);

        writer.append(list);

        while (reader.hasMore()) {

            list = reader.getBeans(50);

            writer.append(list);

        }

        writer.end();


欢迎大家使用，有问题可以联系 
chengxinwen2005@163.com
QQ:112914481