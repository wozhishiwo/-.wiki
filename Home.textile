
1、	//默认select下拉选框第一个option被选中
    	$('select').prop('selectedIndex', 0).attr('selected',true);
2、$(obj).find(".no").val();
3、scrollLeft() 方法返回或设置匹配元素的滚动条的水平位置。
滚动条的水平位置指的是从其左侧滚动过的像素数。当滚动条位于最左侧时，位置是 0。
$("#yfpj").scrollLeft("0");
4、同一个div下不同img标签之间不要留空格；
给img的父元素div标签加上属性font-size:0;
5、解决span或行内元素width属性失效问题 
display:-moz-inline-box; display:inline-block; width:70px
6、js 取json的key和value
	（1）for (var a in data.list_info2){	console.log(a);
            Fw.alertinfo(data.list_info2[a]);	}
（2）$.each(data.list_info2, function(i) {	console.log(data.list_info2[i]);
        console.log(i);		});
7、	js返回上一页并刷新
window.history.go(-1);  //返回上一页
window.history.back();  //返回上一页
//如果要强行刷新的话就是：window.history.back();location.reload();
window.location.go(-1); //刷新上一页
8、渐变色
(1) 设置从左至右
兼容各类浏览器(一般是版本较高的浏览器)，如谷歌、火狐........  
background-image:-webkit-gradient(type,x1 y1, x2 y2, from(开始颜色值),to(结束颜色值), [color-stop(偏移量小数,停靠颜色值),...] );
(2)从上到下渐变
Background-image:
-webkit-gradient(linear,0% 0%,0%,100%,from(#18a1fb),to(#1865e4))
9、垂直居中
.center-y {
    display: flex; align-items: center; justify-content: center;
flex-direction: column;//使子元素仍为块级元素}
10、适配手机屏幕大小
	@media screen and (max-width: 383px) and (min-width: 375px){}
	@media screen and (max-width: 359px) and (min-width: 320px){}
11、同时设置背景色和背景图片
  	background: url("../../../css/img/tag.png") no-repeat #fff;
12、js获取页面高度
document.body.getBoundingClientRect().height;
13、设置字体透明度
filter:alpha(opacity=50);opacity: 0.8;
14、jquery的has
$("div:not(:has(h1))").css("background-color","yellow");
15、圆角+半透明+阴影效果：
#box-shadow2{box-shadow:5px 5px 5px rgba(0,0,0,.4);}
16、设置单词和数字换行
word-wrap:break-word和word-break:break-all
17、筛选元素
（1）closest() 方法获得匹配选择器的第一个祖先元素，从当前元素开始沿 DOM 树向上。
（2）.next(selector)获得匹配元素紧邻的下一个同级元素。
（3）.nextAll(selector)获得匹配元素后面的所有同级元素。
（4）.prev(selector)获得匹配元素紧邻的前一个同级元素（与next相反）
（5）.prevAll(selector)获得当前匹配元素前面的所有同级元素（与nextAll相反）
（6）andSelf():获取指定元素后边的所有同级元素，之后加上指定的元素。
（7）选中所有紧接着没有checked属性的input元素后的p元素，赋予颜色
        $("input:not(:checked)+p").css("background-color", "#CD00CD");
18、多个div并列左右对齐
display: -webkit-flex;-webkit-box-pack: justify;
-webkit-justify-content: space-between;
19、获取页面高度和宽度
strInfo+=\r\n网页可见区域高:+document.body.clientHeight;
strInfo+=\r\n网页可见区域宽:+document.body.offsetWidth+(包括边线的宽);
strInfo+=\r\n网页可见区域高:+document.body.offsetHeight+(包括边线的高);
strInfo+=\r\n网页正文全文宽:+document.body.scrollWidth;
strInfo+=\r\n网页正文全文高:+document.body.scrollHeight;
strInfo+=\r\n网页被卷去的高:+document.body.scrollTop;
strInfo+=\r\n网页被卷去的左:+document.body.scrollLeft;
strInfo+=\r\n网页正文部分上:+window.screenTop;
strInfo+=\r\n网页正文部分左:+window.screenLeft;
strInfo+=\r\n屏幕分辨率的高:+window.screen.height;
strInfo+=\r\n屏幕分辨率的宽:+window.screen.width；
strInfo+=\r\n屏幕可用工作区高度:+window.screen.availHeight;
strInfo+=\r\n屏幕可用工作区宽度:+window.screen.availWidth;

20、js动态加载下拉选择框
var option = new Option( str1, str2 ); 
document.all.s.options[0] = option;
Option是 select 中的选择项,str1 是页面中看到的描述,而str2是这一项的值,比如 
<option value="这里是str2">这里是str1</option>
21、jquery筛选
通过 $(":button") 可以选取所有 type="button" 的 <input> 元素 和 <button> 元素，如果去掉冒号，$("button")只能获取 <button> 元素
	
22、border透明边框隐藏切图，使用投影改变切图颜色
	position:relative;left:-20px;
	border-right:20px solid rgba(0,0,0,.25);filter:drop-shadow(20px 0 #ff0000)
23、如何阻止事件冒泡和默认事件
	function stopBubble(e){
if (e && e.stopPropagation){
e.stopPropagation()
}else
       		window.event.cancelBubble=true
}return false
24、动态向数组添加元素
	var arr = [];	arr.push('new');	 arr.push('element'); arr -> ['new', 'element']
25、绑定事件
	$("#note").trigger("click");
26、修改placeholder颜色
::-webkit-input-placeholder { /* WebKit browsers */
    color:#999;
}
:-moz-placeholder { /* Mozilla Firefox 4 to 18 */
    color:#999;
}
::-moz-placeholder { /* Mozilla Firefox 19+ */
    color:#999;
}
:-ms-input-placeholder { /* Internet Explorer 10+ */
    color:#999;
}
27、
	(1)设备像素比Window.devicePixelRatio
	(2)控制台可编document.body.contentEditable=true
	(3)页面调用手机键盘的搜索按钮
		<from action=”javascript:App.search()”>
		<input type=”search” autocomplete=”off”>
	  </from>

28、Js通过url获取资源

http://www.master8.net:80/seo/?ver=1.0&id=6#imhere

(1)window.location.href		整个URl字符串(在浏览器中就是完整的地址栏)
(2)window.location.protocol	URL 的协议部分	本例返回值:http:
(3)window.location.host		URL 的主机部分	本例返回值:www.master8.net
(4)window.location.port		URL 的端口部分	如果采用默认的80端口(update:即使添加了:80)，那么返回值并不是默认的80而是空字符	本例返回值:”"
(5)window.location.pathname	URL 的路径部分(就是文件地址)	本例返回值:/seo/
(6)window.location.search	查询(参数)部分	除了给动态语言赋值以外，我们同样可以给静态页面,并使用javascript来获得相信应的参数值	本例返回值:?ver=1.0&id=6
(7)window.location.hash	锚点	本例返回值:#imhere

29、css改变图标颜色
	.logo2{
    display: inline-block;
    width: 20px; height: 20px;
    overflow: hidden;
    position: relative;
    left: -20px;
    border-right: 20px solid transparent;
    -webkit-filter: drop-shadow(20px 0);
    filter: drop-shadow(20px 0);
    -webkit-filter: drop-shadow(20px 0px rgb(0,0,0));}
 

30、根据时间戳获取当前日期
getTime:function(obj){
		var date = new Date(obj); //获取一个时间对象
		Y = date.getFullYear() + '-';
		M = (date.getMonth()+1 < 10 ? '0'+(date.getMonth()+1) : date.getMonth()+1) + '-';
		D = date.getDate() + ' ';
		h = date.getHours() + ':';
		m = date.getMinutes() + ':';
		s = date.getSeconds();
		console.log(Y+M+D+h+m+s);
		return Y+M+D+h+m+s;
	},

31、获取当前日期的前几个月
var date = new Date();
var year=date.getFullYear();
var month=date.getMonth()+1;
var str = year.toString()+"-"+ month.toString();
App.months = App.getMonths(str);//得到前四个月

getMonths : function (now) {
	console.log(now);
	var d = new Date(now.replace(/[^\d]/g, "/") + "/1");
	var result = [];
	for(var i = 0; i < 5; i++) {
		d.setMonth(d.getMonth() - 1);
		var m = d.getMonth() + 1;
		m = m < 10 ? "0" + m : m;
		result.unshift(d.getFullYear()+ m);
	}
	console.log(result);
	return result;
},
 

32、计算两个日期之间相差的天数
function GetDateDiff(startDate,endDate) {
    var startTime = new Date(Date.parse(startDate.replace(/-/g,   "/"))).getTime();
    var endTime = new Date(Date.parse(endDate.replace(/-/g,   "/"))).getTime();
    var dates = Math.abs((startTime - endTime))/(1000*60*60*24);
    return  dates;
}

33、查看日志搜索
cat normal.log | grep "短信验证码"

34、将json转为单引号的字符串
var jsonObj = {
        "qq":"321321321",
        "MSN":"asdf@asdf.com",
        "Tel":"0852-8888888"
    };
    var jStr = "{ ";
    for(var item in jsonObj){
        jStr += "'"+item+"':'"+jsonObj[item]+"',";
    }
    jStr += " }";
    alert(jStr);
