<%@ page contentType="text/html;charset=UTF8"%>
<%@ page import="org.apache.commons.fileupload.servlet.*"%>
<%@ page import="org.apache.commons.fileupload.FileItem"%>
<%@ page import="org.apache.commons.fileupload.disk.DiskFileItemFactory"%>
<%@ page
	import="org.apache.commons.fileupload.servlet.ServletFileUpload"%>
<%@ page import="com.splwg.cm.domain.common.CommonHandler"%>
<%@ page import="com.splwg.cm.domain.common.CommonDBHandler"%>
<%@ page import="java.util.Map,java.util.HashMap"%>
<%@ page import="javax.naming.*,javax.sql.DataSource,java.sql.*"%>
<%@page import="org.apache.commons.net.ftp.FTPFile"%>
<%@page import="org.apache.commons.net.ftp.FTP"%>
<%@page import="org.apache.commons.net.ftp.FTPReply"%>
<%@page import="org.apache.commons.net.ftp.FTPClient"%>
<%@page import="java.io.*"%>
<%@page import="java.util.*"%>
<%@page import="java.text.SimpleDateFormat"%>
<%@ page import="com.splwg.base.web.common.ServletHelper"%>

<html dir="ltr" lang="zh-CN">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<script>
	var excpt = false;
</script>
<%!static DataSource ds = null;
	static Object lock = new Object();
	static int fileMaxSize = 10*1024*1024;//10MB
	private static String encoding = "GBK";// FTP编码
	private static String pageEncoding = "UTF-8";//页面编码
	static Map map = new HashMap(); //绝对的根路径
	static {
		map.put("URL", "10.9.2.186");
		map.put("PORT", 21);
		map.put("USER_NAME", "cisftpdh");
		map.put("PASSWORD", "cisftp2014");
		map.put("rootPath", "/DHZY");
	}%>

<%
	response.setCharacterEncoding(pageEncoding);
	request.setCharacterEncoding(pageEncoding);
	String userId = ServletHelper.getRequestContext(request).getUserId();
	//上传处理类
	boolean isMultipart = ServletFileUpload.isMultipartContent(request);

	String uploadName = "";
	String handler = "";
	String seqId = null;
	int iStep = 0;
	long iSequence = 0;
	boolean validate = true;

	if (isMultipart) {
		// Create a factory for disk-based file items
		DiskFileItemFactory factory = new DiskFileItemFactory();

		File repository = new File("/tmp");
		factory.setRepository(repository);

		// Create a new file upload handler
		ServletFileUpload upload = new ServletFileUpload(factory);

		// Parse the request
		List<FileItem> items = upload.parseRequest(request);
		Iterator<FileItem> iter = items.iterator();
		InputStream input = null;
		InputStream isH = null;//传给数据处理类
		InputStream isF = null;//上传ftp
		Map parms = new HashMap();
		while (iter.hasNext()) {
			FileItem item = iter.next();
			if (!item.isFormField()) {
				uploadName = item.getName().replace("\\", "/");
				int spkIndex = uploadName.lastIndexOf("/");
				if (spkIndex > 0) {
					uploadName = uploadName.substring(spkIndex + 1);
				}
				input = item.getInputStream();

				ByteArrayOutputStream baos = new ByteArrayOutputStream();
				byte[] buffer = new byte[1024];
				int len;
				while ((len = input.read(buffer)) > -1) {
					baos.write(buffer, 0, len);
				}
				baos.flush();

				isH = new ByteArrayInputStream(baos.toByteArray());

				isF = new ByteArrayInputStream(baos.toByteArray());
			} else {
				String name = item.getFieldName();
				String value = item.getString();
				System.out.println("name: " + name + ";value: " + value);
				if ("handler".equalsIgnoreCase(name)) {
					handler = value;
				} else if ("sequence".equalsIgnoreCase(name)) {
					seqId = value;
				} else if ("step".equalsIgnoreCase(name)) {
					iStep = Integer.parseInt(value);
				} else {
					parms.put(name, value);
				}
			}
		}
		int size = isH.available();
		Connection conn = null;
		CommonDBHandler dbHandler = null;
		try {

			if (fileMaxSize < size) {
				throw new Exception("OUT_FILE_SIZE_MAX");
			}
			uploadFtp(isF, userId, uploadName);
			Object clz = Class.forName(handler).newInstance();

			dbHandler = ((CommonDBHandler) clz);
			conn = getConnJNDI();
			dbHandler.setConnection(conn);
			System.out.println("=--=> " + parms);
			dbHandler.setReqParms(parms);

			//seqId == null:数据操作
			//seqId != null:数据校验
			if (seqId != null && seqId.trim().length() > 0) {
				dbHandler.setSequence(Long.valueOf(seqId));
			}

			dbHandler.setStep(iStep);
			((CommonHandler) clz).handle(isH);

		} catch (Exception ex) {
			ex.printStackTrace();
			if ("NO_DATA_FOUND".equals(ex.getMessage())) {
%>
<script>
	excpt = true;
	alert("Excel中没有数据");
</script>
<%
	}
			if ("OUT_FILE_SIZE_MAX".equals(ex.getMessage())) {

				System.out.println(ex.getMessage());
%>
<script>
	excpt = true;
	alert("文件大小超过10MB");
</script>
<%
	}
			validate = false;
		} finally {
			//回取Sequence
			if(null!=dbHandler)
				iSequence = dbHandler.getSequence();

			if (conn != null)
				conn.close();
		}
	}
%>

<%
	//回写sequence到UI
	if (iSequence > 0) {
%>
<script>
	var win = window.opener;
	win.document.getElementById("sequence").value =
<%=iSequence%>
	;
<%if (!validate) {%>
	if (!excpt) {
		alert("校验异常，请刷新查看结果!");
	}
<%} else {
					if (iStep == 1) {
						//校验成功后激活上传%>
	win.document.getElementById("upload").disabled = false;
	alert("校验通过!");
<%} else {%>
	alert("操作成功!");
<%}
				}%>
	setTimeout("window.close();", 1000);
</script>
<%
	}
%>
</head>
<body></body>

</html>

<%!/**
			 *  从JNDI获取数据库连接
			 */
	public Connection getConnJNDI() throws SQLException, NamingException {
		synchronized (lock) {
			if (ds == null) {
				Context ctx = null;
				try {
					ctx = new InitialContext();
					ds = (DataSource) ctx.lookup("jdbc/ccb");
				} finally {
					try {
						ctx.close();
					} catch (Exception e) {
						e.printStackTrace();
					}
				}
			}
		}
		return ds.getConnection();
	}

	public void uploadFtp(InputStream is, String userId, String uploadName) {
		int flag = 0;//上传标志
		if (null != is) {
			try {
				SimpleDateFormat formatter= new SimpleDateFormat ("yyyyMMdd"); 
				Calendar cal=Calendar.getInstance();
				String str=formatter.format(cal.getTime())+"/";
				String path = "/FILEBAKUP/";
				uploadName = System.currentTimeMillis() + "_" + userId + "_" + uploadName;
				System.out.println(uploadName);
				newFolder(map,path,str);
				if (uploadFile(map, path+str, uploadName, is)) {
					flag = 1;//上传成功标志1
				}
			} catch (Exception e) {
				// out.write("上传失败！");
				e.printStackTrace();
			}
		}
	}

	/**
	* Description: 向FTP服务器上传文件
	* 
	* @Version1.0
	*
	* @param cfg FTP连接配置 
	*
	* @param path
	*            FTP服务器保存目录,如果是根目录则为“/”
	* @param filename
	*            上传到FTP服务器上的文件名
	* @param input
	*            本地文件输入流
	* @return 成功返回true，否则返回false
	*/
	public static boolean uploadFile(Map cfg, String path, String filename, InputStream input) {
		boolean result = false;

		FTPClient ftpClient = connect(cfg);
		try {
			if (null == ftpClient) {
				System.out.println("连接失败");
				return result;
			}
			// 转移工作目录至指定目录下
			boolean change = ftpClient.changeWorkingDirectory(new String(path.getBytes(encoding), "iso-8859-1"));
			ftpClient.setFileType(FTP.BINARY_FILE_TYPE);
			if (change) {// new String(filename.getBytes(encoding),"iso-8859-1")

				result = ftpClient.storeFile(new String(filename.getBytes(encoding), "iso-8859-1"), input);
				if (result) {
					System.out.println("上传成功!fileName=" + path + filename);
				} else {
					System.out.println("上传失败!fileName=" + path + filename);
				}
			}

		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				close(ftpClient);
				if (null != input) {
					input.close();
				}
			} catch (Exception e) {
				e.printStackTrace();
			}

		}
		return result;
	}

	/**
	 * @param cfg FTP连接配置
	 *
	 * 登录
	 * 
	 * @return
	 */
	public static FTPClient connect(Map cfg) {

		try {
			FTPClient ftpClient = new FTPClient();
			int reply;
			// 如果采用默认端口，可以使用ftp.connect(url)的方式直接连接FTP服务器
			// ftpClient.connect(url);
			ftpClient.setDefaultTimeout(20000);
			ftpClient.connect((String) cfg.get("URL"), (Integer) cfg.get("PORT"));// 连接FTP服务器
			// 登录
			ftpClient.login((String) cfg.get("USER_NAME"), (String) cfg.get("PASSWORD"));

			// 检验是否连接成功
			reply = ftpClient.getReplyCode();

			if (!FTPReply.isPositiveCompletion(reply)) {
				System.out.println("连接失败code:" + reply);
				ftpClient.disconnect();
				return null;
			}
			ftpClient.setControlEncoding(encoding);
			ftpClient.enterLocalPassiveMode();
			return ftpClient;
		} catch (Exception e) {
			e.printStackTrace();
			return null;
		}
	}

	/**
	 * 退出并且关闭连接
	 */
	public static void close(FTPClient ftpClient) {
		try {
			if (null != ftpClient && !ftpClient.isConnected())
				ftpClient.logout();
			if (ftpClient.isConnected()) {
				try {
					ftpClient.disconnect();
				} catch (Exception ioe) {
				}
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	/**
	 * Description: 创建FTP目录
	 * 
	 * @Version1.0
	 *
	 * @param cfg FTP连接配置 
	 *
	 * @param path
	 *            FTP服务器保存目录,如果是根目录则为“/”
	 * @param filename
	 *            上传到FTP服务器上的文件名
	 * @return 成功返回true，否则返回false
	 */
	public static boolean newFolder(Map cfg, String path, String filename) {
		FTPClient ftpClient = connect(cfg);
		try {
			if (null == ftpClient) {
				System.out.println("连接失败");
				return false;
			}
			String[] dirs  = filename.split("/");
			for(int i =0; i<dirs.length ; i++){
				if(dirs[i].length()>0){
					newSubFolder(ftpClient, path, dirs[i]);
					 path += "/"+dirs[i];
				}
				 
			}
			return true;
		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			close(ftpClient);

		}
		return false;
	}

	//创建多层目录
	public static boolean newSubFolder(FTPClient ftpClient, String path, String fileName) throws IOException{
		boolean result = false;
		// 转移工作目录至指定目录下
		boolean change = ftpClient.changeWorkingDirectory(new String(path.getBytes(encoding), "iso-8859-1"));
		if (change) {
		System.out.println(path+ fileName);
			result = ftpClient.makeDirectory(new String(fileName.getBytes(encoding), "iso-8859-1"));
		}
		return false;
	}
	%>