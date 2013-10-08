<div class="blog_content">
    <div class="iteye-blog-content-contain" style="font-size: 14px;">
<p> </p>
<h1>几点说明：</h1>
<p>1.  asyncload是做为一个jar包形式，做为工具包提供，非独立服务. </p>
<p>2.  asyncload的工作原理主要为切面拦截，所以需要在原先的代码中进行埋点，比如可以人为控制异步并发的粒度.  (区别于协程的重编译模式)</p>
<p> </p>
<h1>使用:</h1>
<p>1.  下载jar包</p>
<p>maven工程，groupId/artifactId信息： </p>
<pre class="java" name="code">&lt;dependency&gt;
    &lt;groupId&gt;com.alibaba.asyncload&lt;/groupId&gt;
    &lt;artifactId&gt;asyncload&lt;/artifactId&gt;
    &lt;version&gt;x.y.z&lt;/version&gt;
&lt;/dependency&gt;</pre>
<p>非maven工程：</p>
<p>  访问：<a href="http://central.maven.org/maven2/com/alibaba/asyncload/asyncload/" style="font-size: 12px; line-height: 1.5;">http://central.maven.org/maven2/com/alibaba/asyncload/asyncload/</a>，选择对应的版本进行下载. </p>
<p> </p>
<p>2.  加入spring配置</p>
<p>比如新增spring配置文件bean-asyncload.xml</p>
<p>定义配置：</p>
<pre class="xml" name="code">&lt;?xml version="1.0" encoding="GB2312"?&gt;
&lt;!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN" "http://www.springframework.org/dtd/spring-beans-2.0.dtd"&gt;
&lt;beans default-autowire="byName"&gt;
	&lt;!-- async相关配置 --&gt;
	&lt;bean id="asyncLoadExecutor" class="com.alibaba.asyncload.AsyncLoadExecutor" init-method="initital" destroy-method="destory"&gt;
		&lt;property name="poolSize" value="10" /&gt; &lt;!-- 异步线程池大小 --&gt;
		&lt;property name="acceptCount" value="100" /&gt;
		&lt;property name="mode" value="REJECT" /&gt;
	&lt;/bean&gt;
	&lt;bean id="asyncLoadConfig" class="com.alibaba.asyncload.AsyncLoadConfig"&gt;
		&lt;property name="defaultTimeout" value="0" /&gt;
		&lt;property name="needThreadLocalSupport" value="false" /&gt;
		&lt;property name="needBarrierSupport" value="false" /&gt;
	&lt;/bean&gt;
	&lt;!-- 异步加载模板类 --&gt;
	&lt;bean id="asyncLoadTemplate" class="com.alibaba.asyncload.impl.template.AsyncLoadTemplate" &gt;
		&lt;property name="executor" ref="asyncLoadExecutor" /&gt;
		&lt;property name="config" ref="asyncLoadConfig" /&gt;
	&lt;/bean&gt;
	&lt;!--  并行加载拦截器 --&gt;
	&lt;bean id="asyncLoadInterceptor" class="com.alibaba.asyncload.impl.spring.AsyncLoadInterceptor" &gt;
		&lt;property name="asyncLoadTemplate" ref="asyncLoadTemplate" /&gt;
	&lt;/bean&gt;
	
	&lt;bean class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator"&gt;
   		&lt;property name="optimize" value="false"/&gt;
   		&lt;property name="proxyTargetClass" value="false" /&gt;
        &lt;property name="beanNames"&gt;
        	&lt;list&gt;
        		&lt;value&gt;xxxService&lt;/value&gt; &lt;!-- 指定具体需要做异步拦截的service bean即可 --&gt;
        	&lt;/list&gt;
        &lt;/property&gt;
        &lt;property name="interceptorNames"&gt;
        	&lt;list&gt;
	            &lt;value&gt;asyncLoadInterceptor&lt;/value&gt;
        	&lt;/list&gt;
        &lt;/property&gt;
     &lt;/bean&gt;
&lt;/beans&gt;</pre>
<p> </p>
<p>3.  spring的applicationContext中locations加入bean-asyncload.xml，使其生效即可.  </p>
<p> </p>
<p>具体详细的配置可参见：[[用户手册]]</p>
</div>