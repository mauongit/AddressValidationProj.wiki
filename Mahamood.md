http://developwithstyle.com/articles/2010/05/14/jquery-ui-autocomplete-is-it-any-good/

autocom:

var cache = {};

$(document).ready(function() {
        $(function() {
                $("#search").autocomplete({     
                source : function(request, response) {
                	

                	var term          = request.term.toLowerCase(),
                    element       = this.element,
                    cache         = this.element.data('autocompleteCache') || {},
                    foundInCache  = false;

                $.each(cache, function(key, data){
                  if (term.indexOf(key) === 0 && data.length > 0) {
                    response(data);
                    foundInCache = true;
                    return;
                  }
                });

                  if (foundInCache) return;


                $.ajax({
                        url : "SearchController",
                        type : "GET",
                        data : {
                                term : request.term
                        },
                        dataType : "json",
                        success : function(data) {
                        	cache[term] = data;
                            element.data('autocompleteCache', cache);


                                response(data);
                        }
                });
        },
        minLength: 2

});
});
});




DBConnManegr:
package com.dao;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnectionManager {
	 
    private static Connection connection;
    public DBConnectionManager(){}
     
    public DBConnectionManager(String dbURL, String user, String pwd) throws ClassNotFoundException, SQLException{
        Class.forName("oracle.jdbc.xa.client.OracleXADataSource");
        connection = DriverManager.getConnection(dbURL, user, pwd);
    }
     
    public Connection getConnection(){
        return connection;
    }
}


AppContextList:

package com.servlet;


import java.io.File;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
 

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletContext;
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;
import javax.servlet.annotation.WebListener;
import javax.servlet.http.HttpSession;

import com.dao.DBConnectionManager;
import com.vo.AddressVO;
 

 
@WebListener
public class AppContextListener implements ServletContextListener {
 
    public void contextInitialized(ServletContextEvent servletContextEvent) {
    	long start = System.currentTimeMillis();
    	
    	
        ServletContext ctx = servletContextEvent.getServletContext();
         
        //initialize DB Connection
        String dbURL = ctx.getInitParameter("dbURL");
        String user = ctx.getInitParameter("dbUser");
        String pwd = ctx.getInitParameter("dbPassword");
         
        try {
            DBConnectionManager connectionManager = new DBConnectionManager(dbURL, user, pwd);
            ctx.setAttribute("DBConnection", connectionManager.getConnection());
            System.out.println("TEST DB Connection initialized successfully.");
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        Map<String, List<AddressVO>> resultMap= new HashMap<String, List<AddressVO>>();
		List <AddressVO> addressVOList = new ArrayList<AddressVO>();
		int size =0;
		/* try {
			PreparedStatement ps =   ((Connection) ctx.getAttribute("DBConnection")).prepareStatement("select * from store_locator_main");
			 ResultSet rs = ps.executeQuery();
			 System.out.println("Column Count: "+rs.getMetaData().getColumnCount());
             while (rs.next()) {
             	AddressVO  addressVO = new AddressVO();
             	size++;
                 
             	//addressVO.setId(rs.getString("id"));
 				addressVO.setAddress1(rs.getString("address1"));
 				addressVO.setAddress2(rs.getString("address2"));
 				addressVO.setAddress3(rs.getString("address3"));
 				addressVO.setState(rs.getString("state"));
 				addressVO.setCity(rs.getString("city"));
 				addressVO.setZip(rs.getString("zip"));
 				//addressVO.setCountry(rs.getString("country"));
 				addressVOList.add(addressVO);
 				//list.add(rs.getString("address1"));
 				resultMap.put(rs.getString("address1"), addressVOList);
             }
             System.out.println("Data Population Completed");
             ctx.setAttribute("resultMap", resultMap);
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}*/
		 long time = System.currentTimeMillis() - start;
		// System.out.println("Record Count : "+size);
		 System.out.println("Total time took to startup : "+time );
    }
 
    public void contextDestroyed(ServletContextEvent servletContextEvent) {
        Connection con = (Connection) servletContextEvent.getServletContext().getAttribute("DBConnection");
        try {
            con.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
     
}


controller:

package com.servlet;

import java.io.IOException;
import java.sql.Connection;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.dao.DataDao;
import com.google.gson.Gson;

public class Controller extends HttpServlet {
        private static final long serialVersionUID = 1L;

        protected void doGet(HttpServletRequest request,
                HttpServletResponse response) throws ServletException, IOException {

                response.setContentType("application/json");
                try {
                        String term = request.getParameter("term");
                        //System.out.println("Data from ajax call " + term);
                       //Connection connection = (Connection) getServletContext().getAttribute("DBConnection");
                        DataDao dataDao = new DataDao();
                        List <String> addressVOList = dataDao.getFrameWork(request,response,term);

                        String searchList = new Gson().toJson(addressVOList);
                        
                        //CacheTestManager cacheManagerTestProgram1 = new  CacheTestManager();
                       // System.out.println("begin caching");
                        //cacheManagerTestProgram1.getCacheObject(term,searchList);
                       // System.out.println("end caching");
                        response.getWriter().write(searchList);
                } catch (Exception e) {
                        System.err.println(e.getMessage());
                }
        }
}


web.xml
:+1: 
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
  <display-name>AddressValidationProj</display-name>
  <welcome-file-list>
   <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
<context-param>
    <param-name>dbUser</param-name>
    <param-value>psource</param-value>
  </context-param>
  <context-param>
    <param-name>dbPassword</param-name>
    <param-value>psource</param-value>
  </context-param>
  <context-param>
    <param-name>dbURL</param-name>
    <param-value>jdbc:oracle:thin:@vzwamwmsdev-scan.sdc.vzwcorp.com:2051/vzwdev</param-value>
  </context-param>
  <!-- <context-param>
    <param-name>log4j-config</param-name>
    <param-value>WEB-INF/log4j.xml</param-value>
  </context-param>
   
  <error-page>
    <error-code>404</error-code>
    <location>/AppErrorHandler</location>
  </error-page>
  <error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>/AppErrorHandler</location>
  </error-page>
   
  <filter>
    <filter-name>AuthenticationFilter</filter-name>
    <filter-class>com.journaldev.servlet.filters.AuthenticationFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>AuthenticationFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping> -->
<servlet>
  <servlet-name>SearchController</servlet-name>
<servlet-class>com.servlet.Controller</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>SearchController</servlet-name>
  <url-pattern>/SearchController</url-pattern>
</servlet-mapping>
</web-app>

DataDao:

package com.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.vo.AddressVO;

public class DataDao {
        private Connection connection;
        private Map<String, List<AddressVO>> resultMap;
		private List <AddressVO> addressVOList = new ArrayList<AddressVO>();
		ArrayList<String> list = new ArrayList<String>();

        public DataDao() throws Exception {
               //  connection = DBUtility.getConnection();
        }
       // DBConnectionManager connMgr = new DBConnectionManager();

        public List <String> getFrameWork(HttpServletRequest request, HttpServletResponse response, String frameWork) {
        	try{
        
        PreparedStatement ps = null;
        String data;
        
		
		 connection = (Connection) request.getServletContext().getAttribute("DBConnection");
		// resultMap =  ((Map<String, List<AddressVO>>) request.getServletContext().getAttribute("resultMap"));
		 
		 /*for (Entry<String, List<AddressVO>> entry : resultMap.entrySet()) {
	           System.out.println(entry.getKey());
	            System.out.println(entry.getValue());
	            while(entry.getKey().contains(frameWork)){
	            	addressVOList.addAll((entry.getValue()));
	            	System.out.println("AddressVO List Size: "+addressVOList.size());
	            	for(AddressVO eachaddressVO : addressVOList){
	            		//list.add(eachaddressVO.getAddress1());
	            	}
	            	
	            }
	        }*/
		 
        try {
        	
        	 ps = connection.prepareStatement("select * from store_locator_main WHERE address1  LIKE ?");
                ps.setString(1, frameWork + "%");
                //System.out.println(frameWork);
                //System.out.println(ps.toString());
                ResultSet rs = ps.executeQuery();
                while (rs.next()) {
                	//AddressVO  addressVO = new AddressVO();
                    
                	//addressVO.setId(rs.getString("id"));
    				//addressVO.setAddress1(rs.getString("address1"));
    				/*addressVO.setAddress2(rs.getString("address2"));
    				addressVO.setAddress3(rs.getString("address3"));*/
    				//addressVO.setState(rs.getString("state"));
    				//addressVO.setCity(rs.getString("city"));
    				//addressVO.setPostalcode(rs.getString("postal_code"));
    				//addressVO.setCountry(rs.getString("country"));
    				//addressVOList.add(addressVO);
    				list.add(rs.getString("address1"));
    				//resultMap.put(rs.getString("id"), addressVOSet);
    				
    				
    				
    				
                }
        } catch (Exception e) {
                System.out.println(e.getMessage());
        }
        	}catch(Exception e){
        		e.printStackTrace();
        	}
		 System.out.println("Result List SIZE:: "+list.size());
        return list;
}
}
