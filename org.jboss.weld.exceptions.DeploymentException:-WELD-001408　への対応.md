glassfish3 + wicket を wildfly11Betaへの移行作業

有名なエラー
org.jboss.weld.exceptions.DeploymentException: WELD-001408: Unsatisfied dependencies for type XXXXX with qualifiers @Default
への対応策

1.jarは多重にロードされるかどうか
  Inject対象のJarファイルは多重起動された場合、該当エラーが発生する。

  pom.xmlファイルを見直し、dependencyのところ [<scope>provided</scope>]があるかどうかを確認してください。
　Inject対象のJarファイルは複数箇所に存在するかどうかを確認してください。
　
2.CDI1.2?
  WEB-INF/配下にある　beans.xml が存在するかどうか、存在する場合、「bean-discovery-mode="all">」があるかどうかを確認してください。

<beans xmlns="http://xmlns.jcp.org/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="
      http://xmlns.jcp.org/xml/ns/javaee
      http://xmlns.jcp.org/xml/ns/javaee/beans_1_1.xsd"
    bean-discovery-mode="all">
</beans>

CDI1.0を使ってビルドした場合、特にご注意ください。

参照資料：

https://docs.oracle.com/javaee/7/tutorial/cdi-adv001.htm

https://www.ibm.com/support/knowledgecenter/ja/SSEQTP_8.5.5/com.ibm.websphere.wlp.doc/ae/cwlp_cdi_behavior.html

http://www.cdi-spec.org/news/2014/04/14/CDI-1_2-released/

http://docs.jboss.org/cdi/spec/1.2/cdi-spec-diff.html

3.jboss-deployment-structure.xml　の問題
別のjarを参照している場合、bean.xmlファイルがあるなのに、該当エラーが出る。

jboss-deployment-structure.xmlを再度チェックして、「meta-inf="import"」があるかどうかを確認してください。

<module name="com.leonbase.common" **export="true" meta-inf="import"/**>    

参照資料：
https://docs.jboss.org/author/display/WFLY10/CDI+Reference