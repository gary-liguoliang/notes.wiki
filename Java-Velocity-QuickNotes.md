**java**
```java
public static void main(String[] args) throws IOException {
        Velocity.init();
        VelocityContext context = new VelocityContext();

        context.put("id", "SK001BAR001");
        Template template = null;


        VelocityEngine ve = new VelocityEngine();
        ve.setProperty(RuntimeConstants.RESOURCE_LOADER, "classpath");
        ve.setProperty("classpath.resource.loader.class", ClasspathResourceLoader.class.getName());
        ve.init();


        template = ve.getTemplate("request.vm");


        StringWriter stringWriter = new StringWriter();
        template.merge(context, stringWriter);

        System.out.println(stringWriter.toString());



        FileWriter writer = new FileWriter(new File("out.xml"));
        writer.write(stringWriter.toString());
        writer.flush();
        writer.close();
   }
```

**vm template**
```
<Trade>$TradeId</Trade>
```