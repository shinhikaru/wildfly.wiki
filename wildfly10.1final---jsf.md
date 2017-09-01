初めて

JSFとは
–JavaベースのWebアプリケーションフレームワークである。
–JSFによる開発の特徴は、StrutsやRuby on RailsなどのようなHTTPリクエスト・ベースでの開発ではなく、画面に配置したコンポーネントに処理をひも付けるコンポーネント・ベースの開発になる点である。
　テキストフィールドやボタンなどのコンポーネントの中に実行したいアクションなどを組み込むことができるため、コンポーネント駆動型のフレームワークである。
–JSFを利用してWebアプリケーションを構築する際には、ブラウザなどに表示されるプレゼンテーションの部分と、アプリケーションのロジックを実装する部分をそれぞれ実装する。
–アプリケーションのロジックでは、入力データに対する整合性のチェックや、データ変換を行うコンバージョン、画面遷移の仕組み、入力データの変更通知やボタンが押下されたといった、ユーザの操作に起因するイベント処理などをJSFを利用して実装する。
　DB連携やビジネスロジック等は別途、JPAやEJBといった技術と連携して実装する。
–UIコンポーネントの状態は、クライアントが新しいページをリクエストした際に保存され、リクエストに対するレスポンスが返されるときに復帰される。
–JSFは当初、画面表示技術にJavaServerPages (JSP) を用いていたが、2.0以降はFaceletsが採用されている。

Faceletsとは　
–Faceletsは、JSFのために開発されたWebテンプレートエンジンである。
–Faceletsのテンプレートは主にXHTMLで作成される。テンプレートを記述する方法としては、Facelets独自のタグを直接埋め込む。

■環境構築
　　環境情報　
　　Java	1.8.0_60	
    wildfly	wildfly-10.1.0.Final	
    JSF	        2.2.8	
        資材ダウロード
        http://central.maven.org/maven2/com/sun/faces/jsf-api/2.2.8/
        http://central.maven.org/maven2/com/sun/faces/jsf-impl/2.2.8/


jsf-api-2.2.8.jarを下記のフォルダに置きます。
{wildfly_home}\modules\system\layers\base\javax\faces\api\main

module.xmlファイルにて、色掛け文字のように改修します。
<module xmlns="urn:jboss:module:1.3" name="javax.faces.api">
    <dependencies>
        <module name="com.sun.jsf-impl"/>
        <module name="javax.enterprise.api" export="true"/>
        <module name="javax.servlet.api" export="true"/>
        <module name="javax.servlet.jsp.api" export="true"/>
        <module name="javax.servlet.jstl.api" export="true"/>
        <module name="javax.validation.api" export="true"/>
        <module name="org.glassfish.javax.el" export="true"/>
        <module name="javax.api"/>
    </dependencies>

    <resources>
        <!--
        <resource-root path="jboss-jsf-api_2.2_spec-2.2.13.jar"/>
        -->
        <resource-root path="jsf-api-2.2.8.jar"/>
    </resources>
</module>


jsf-impl-2.2.8.jarを下記のフォルダに置きます。
{wildfly_home}\modules\system\layers\base\com\sun\jsf-impl\main

module.xmlファイルにて、色掛け文字のように改修します。
<module xmlns="urn:jboss:module:1.3" name="com.sun.jsf-impl">
    <properties>
        <property name="jboss.api" value="private"/>
    </properties>

    <dependencies>
        <module name="javax.faces.api"/>
        <module name="javaee.api"/>
        <module name="javax.servlet.jstl.api"/>
        <module name="org.apache.xerces" services="import"/>
        <module name="org.apache.xalan" services="import"/>
        <module name="org.jboss.weld.core"/>
        <module name="org.jboss.weld.spi"/>

        <!-- TODO WFLY-5966 validate the need for these and remove if not needed.
             Prior to WFLY-5922 they were exported by javax.ejb.api and
             reexported by javaee.api. -->
        <module name="javax.xml.rpc.api"/>
        <module name="javax.rmi.api"/>
        <module name="org.omg.api"/>
    </dependencies>

    <resources>
         <!-- 
        <resource-root path="jsf-impl-2.2.13.SP1.jar"/>
        -->
        <resource-root path="jsf-impl-2.2.8.jar"/>
    </resources>
</module>


