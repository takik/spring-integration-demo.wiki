<h3>Overview</h3>
Support the well-known <a href="http://www.eaipatterns.com">Enterprise Integration Patterns, </a>Spring Integration enables lightweight messaging with external systems via declarative adapters.

This post will introduce the framework and we'll see over a use case how its use is very simple and magical :)

githup sources: https://github.com/takik/spring-integration-demo/tree/master/spring-integration-demo
<h3>Use Case</h3>
Story: My server machine needs to integrate any csv File located in a shared drive

Given: The files are sent over FTP/SFTP

When : The file size not exceeding 1000 bytes and file extension is zip or csv

Then:	
<li>print content to console.</li>
<li>archive original file.</li>
<li>send email notification. the original file as attachment</li>

<h3>Dependencies</h3>
[sourcecode language="xml"]
<dependency>
	<groupId>org.springframework.integration</groupId>
	<artifactId>spring-integration-file</artifactId>
	<version>4.2.5.RELEASE</version>
</dependency>
<dependency>
	<groupId>org.springframework.integration</groupId>
	<artifactId>spring-integration-mail</artifactId>
	<version>4.2.5.RELEASE</version>
</dependency>
[/sourcecode]
<h3>Project Configuration</h3>
The configuration can be simplified using the file specific namespace. To do this use the following template.

[sourcecode language="xml"]
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:int="http://www.springframework.org/schema/integration"
	xmlns:int-file="http://www.springframework.org/schema/integration/file"
	xmlns:int-zip="http://www.springframework.org/schema/integration/zip"
	xmlns:task="http://www.springframework.org/schema/task" xmlns:int-mail="http://www.springframework.org/schema/integration/mail"
	xmlns:util="http://www.springframework.org/schema/util"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans.xsd
	http://www.springframework.org/schema/integration
	http://www.springframework.org/schema/integration/spring-integration.xsd
	http://www.springframework.org/schema/integration/file
	http://www.springframework.org/schema/integration/file/spring-integration-file.xsd
	http://www.springframework.org/schema/integration/zip
	http://www.springframework.org/schema/integration/zip/spring-integration-zip.xsd
	http://www.springframework.org/schema/task
	http://www.springframework.org/schema/task/spring-task.xsd
	http://www.springframework.org/schema/integration/mail
	http://www.springframework.org/schema/integration/mail/spring-integration-mail.xsd
	http://www.springframework.org/schema/util
	http://www.springframework.org/schema/util/spring-util.xsd">
[/sourcecode]
<h3>Project Graph for the implementation</h3>
The Spring Integration Graph View packaged with STS is just brilliant.
So the xml configuration for Spring Integration is showing as a graphical view.

to get this into your eclipse: http://dist.springsource.com/release/TOOLS/update/e4.4/

<img class=" size-full wp-image-239 aligncenter" src="https://raw.githubusercontent.com/takik/spring-integration-demo/master/spring-integration-demo/src/main/resources/META-INF/SI_filemaildemo.png" alt="Screenshot from 2016-03-01 22:05:10" width="1855" height="1056" />
<h3>File Inbound Channel Adapter</h3>
Within this namespace you can reduce the FileReadingMessageSource and wrap it in an inbound Channel Adapter like this

[sourcecode language="xml"]
<int-file:inbound-channel-adapter id="filesIn"
	directory="${project.build.directory}/input" filename-pattern="*.*"
	prevent-duplicates="true">
	<int:poller id="poller" cron="0/5 * * * * *"
		max-messages-per-poll="2" />
</int-file:inbound-channel-adapter>
[/sourcecode]

This entry point will look for files every five seconds. each request can bring one or more files/messages.
<h3>Chaining Messages</h3>
The chain simplifies configuration while internally maintaining the same degree of loose coupling between components, and it is trivial to modify the configuration if at some point a non-linear arrangement is required.

The chain receives messages from filesIn adapter and produce another message to routingChannel.

[sourcecode language="xml"]
<int:chain input-channel="filesIn" output-channel="routingChannel">
	<int:splitter id="fileSplitter" />
	<!-- File with size > 1000 byte will be discarted -->
	<int:filter id="bigFileFilter" expression="!(payload.length() >= 1000)"
		discard-channel="bigFilesOut" />

	<int:header-enricher id="HeaderEnricher">
		<int:header name="file_extension"
			expression="payload.getName().substring(payload.getName().lastIndexOf('.'))" />
		<int:header name="file_name" expression="payload.getName()" />
	</int:header-enricher>
	<int-file:file-to-bytes-transformer
		id="fileToData" delete-files="true" />
</int:chain>
[/sourcecode]

- The Splitter is a component whose role is to partition a message in several parts, and send the resulting messages to be processed independently
- The Filter is used to decide whether a Message should be passed along or dropped based on some criteria. in our case big files will be moved to bigfile folder.
[sourcecode language="java"]
<int-file:outbound-channel-adapter
	id="bigFilesOut" directory="${project.build.directory}/big"
	delete-source-files="true" />
[/sourcecode]
- header-enricher is used to enrich the message with the fie_extension attribute
- file-to-bytes-transformer will reduce the file into a byte Array object, the delete-files="true" means that the original file will be deleted from disk after transformation

<h3>Pretty way for logging</h3>
The interceptor placed on the routingChannel will log each message passing through the channel. 
[sourcecode language="xml"]
<int:channel id="routingChannel">
	<int:interceptors>
		<int:wire-tap channel="loggingChannel" />
	</int:interceptors>
</int:channel>
<int:logging-channel-adapter id="loggingChannel"
	level="INFO"
	expression="'Processing file: ' + headers.file_name + ' (' + payload.length + ' bytes) '" />
[/sourcecode]

<h3>Routing Messages</h3>
now the Message will be routed to parallelMessageChannel. the header name "file_extension" will decide which channel should receive the message.

[sourcecode language="xml"]
<int:header-value-router id="fileTypeRouter"
	default-output-channel="otherFilesOut" header-name="file_extension"
	input-channel="routingChannel" resolution-required="false">
	<int:mapping value=".csv" channel="parallelMessageChannel" />
	<int:mapping value=".zip" channel="zipFileChannel" />
</int:header-value-router>
[/sourcecode]

File with extension  != "csv or zip" must be copied to the others folder  by adding a <b>default-output-channel</b> to <b>fileTypeRouter</b> :

[sourcecode language="xml"]
<int-file:outbound-channel-adapter
	id="otherFilesOut" directory="${project.build.directory}/others"
	delete-source-files="true" />
[/sourcecode]

<h3>Broadcast Message to subscribers</h3>
The PublishSubscribeChannel broadcasts any Message sent to it to all of its subscribed handlers

[sourcecode language="xml"]
<task:executor id="copyMessageExecutor" pool-size="3" />
<int:publish-subscribe-channel id="parallelMessageChannel"
	task-executor="copyMessageExecutor" />
[/sourcecode]

The <a href='http://docs.spring.io/spring/docs/current/spring-framework-reference/html/scheduling.html'>Task Executor</a> component enables configuration of a thread-pool for dispatching messages to subscribed handlers.
<h3>Subscribers</h3>
Each Subscriber will process message in a separated thread

<h6>First Subscriber : The mail outbound-channel-adapter component will send mail with the given file as attachment</h6>
[sourcecode language="xml"]
<int-mail:header-enricher id="mailEnricher"
	input-channel="parallelMessageChannel" output-channel="notifyProcessingFile">
	<int-mail:from value="mail@gmail.com" />
	<int-mail:subject
		expression="'The Csv File: ' + headers.file_name +' was processed in success !'" />
	<int-mail:to value="mail@gmail.com" />
	<int-mail:attachment-filename expression="headers.file_name" />
</int-mail:header-enricher>
<int-mail:outbound-channel-adapter
	id="notifyProcessingFile" host="smtp.gmail.com" username="mail@gmail.com"
	password="password" java-mail-properties="javaMailProperties" />
<util:properties id="javaMailProperties">
	<prop key="mail.smtp.starttls.enable">true</prop>
	<prop key="mail.debug">false</prop>
	<prop key="mail.transport.protocol">smtp</prop>
	<prop key="mail.smtp.host">smtp.gmail.com</prop>
	<prop key="mail.smtp.port">587</prop>
</util:properties>
[/sourcecode]

<h6>Second Subscriber :The service-activator calls a bean method for csv content printing</h6>

[sourcecode language="java"]
<int:service-activator id="printCsv"
	input-channel="parallelMessageChannel" ref="csvFileReader" method="printCsv" />
[/sourcecode]

The csvFileReader implementation :
[sourcecode language="java" collapse="true"]
@Component
public class CsvFileReader {

	Logger logger = LoggerFactory.getLogger(CsvFileReader.class);

	public void printCsv(final Message<byte[]> message) throws IOException {

		String fileName = (String) message.getHeaders().get(
				FileHeaders.FILENAME);

		ByteArrayInputStream bais = new ByteArrayInputStream(
				message.getPayload());

		logger.info("Reading Csv Byte from file {} :", fileName);

		CSVReader reader = new CSVReader(new InputStreamReader(bais));

		String[] line = null;
		while ((line = reader.readNext()) != null) {
			for (String s : line)
				System.out.print(s+"\t");
			System.out.println();
		}
		reader.close();
	}
}
[/sourcecode]
<h6>Third Subscriber :The data2zip transformer will process compressing and delegate the resulting zip file to the file:outbound-channel-adapter</h6>

[sourcecode language="xml"]
<int:transformer id="archiver" input-channel="parallelMessageChannel"
	output-channel="archiveFilesOut" ref="byteArrayToZipTransformer"
	method="zip" />
[/sourcecode]

The byteArrayToZipTransformer implementation :
[sourcecode language="java" collapse="true"]
@Component
public class ByteArrayToZipTransformer {

private final Logger LOGGER = LoggerFactory
		.getLogger(ByteArrayToZipTransformer.class);

public Message<byte[]> zip(final Message<byte[]> message) throws Exception {
	final String fileName = (String) message.getHeaders().get(
			FileHeaders.FILENAME);
	
	final InputStream is = new ByteArrayInputStream(message.getPayload());
	final ByteArrayOutputStream out = new ByteArrayOutputStream();
	final ZipOutputStream zipOutput = new ZipOutputStream(out);
	zipOutput.setLevel(Deflater.BEST_SPEED);
	try {
		zipOutput.putNextEntry(new ZipEntry(fileName));
	} catch (IOException e) {
		throw new IllegalStateException(
				"Error while adding a new Zip File Entry (File name: '"
						+ fileName + "').", e);
	}
	IOUtils.copy(is, zipOutput);
	zipOutput.close();
	
	LOGGER.info("File Archived {}", fileName + ".zip");
	
	final Message<byte[]> zipMessage = MessageBuilder
			.withPayload(out.toByteArray())
			.setHeader(FileHeaders.FILENAME, fileName + ".zip")
			.copyHeadersIfAbsent(message.getHeaders()).build();
	return zipMessage;
	}
}
[/sourcecode]
The file:outbound-channel-adapter will put the zip file to the target folder:

[sourcecode language="xml"]
<int-file:outbound-channel-adapter
	id="archiveFilesOut" directory="${project.build.directory}/archive"
	delete-source-files="true" />
[/sourcecode]


<h3>Testing </h3>

<h5>Filtering</h5>
[sourcecode language="java"]
@Autowired
private MessageChannel filesIn;

@Test
public void testFilter() throws InterruptedException, URISyntaxException {

	File file = null;
	file = getFile("/FILES/bigFile.csv");
	
	Assert.assertTrue(file.exists());
	Assert.assertTrue(file.length()>1000);
	
	boolean isSent = filesIn.send(MessageBuilder.withPayload(file).build());
	Assert.assertTrue(isSent);
	
	Thread.sleep(2000);
	
	File bigFile = FileUtils
			.getFile(TARGET_PATH + "/big/bigFile.csv");
	
	Assert.assertNotNull(bigFile.exists());
}
[/sourcecode]


<h5>Test routing mechanism</h5>

[sourcecode language="java"]
@Test
public void testRooting() throws URISyntaxException, InterruptedException {

	File file =getFile("/FILES/users.pdf");
	Assert.assertTrue(file.exists());

	boolean isSent = filesIn.send(MessageBuilder.withPayload(file).build());
	Assert.assertTrue(isSent);

	Thread.sleep(2000);

	File otherFile = FileUtils.getFile(TARGET_PATH + "/others/users.pdf");

	Assert.assertTrue(otherFile.exists());
}
[/sourcecode]

<h5>Test integration</h5>

[sourcecode language="java"]
@Test
public void testIntegrate() throws InterruptedException, URISyntaxException {

	File file = null;
	file = getFile("/FILES/users.csv");

	Assert.assertTrue(file.exists());

	boolean isSent = filesIn.send(MessageBuilder.withPayload(file).build());
	Assert.assertTrue(isSent);

	Thread.sleep(2000);

	File zipFile = FileUtils
			.getFile(TARGET_PATH + "/archive/users.csv.zip");

	Assert.assertNotNull(zipFile.exists());

}
[/sourcecode]