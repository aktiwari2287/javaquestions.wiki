`package com.authservice.authservice;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.Charset;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;

public class GetGoals {

	public static int getGoals(String endpoint, String teamgoalsValue) {
		Object resultObj = null;
		try {
			URL url = new URL(endpoint);
			System.out.println(endpoint);
			HttpURLConnection uc = (HttpURLConnection) url.openConnection();
			if (uc.getResponseCode() == HttpURLConnection.HTTP_OK) {
				InputStream is = uc.getInputStream();
				BufferedReader br = new BufferedReader(new InputStreamReader(is, Charset.forName("UTF-8")));
				String line = "";
				String content = "";
				while ((line = br.readLine()) != null) {
					content = content + line;
				}
				content = content.substring(content.indexOf("["), content.indexOf("]") + 1);
				String fun = "function fun() { \r\n" + "\r\n" + "\r\n" + "var obj = " + content + ";"
						+ "var count =0;\r\n" + "for(var i=0;i<obj.length;i++) {\r\n"
						+ "    count = count + parseInt(obj[i]." + teamgoalsValue + ");\r\n" + "}\r\n"
						+ "return count;\r\n" + "}; fun();";
				resultObj = new ScriptEngineManager().getEngineByName("javascript").eval(fun);
			} else {
				throw new IOException(uc.getResponseMessage());
			}
		} catch (Exception er) {
			System.out.println(er);
		}
		System.out.println(resultObj);
		return (int) (double) resultObj;
	}

	public static int getTotalGoals(String team, int year) {
		String team1URL = "https://jsonmock.hackerrank.com/api/football_matches?year=" + year + "&team1=" + team
				+ "&page=1";
		String team2URL = "https://jsonmock.hackerrank.com/api/football_matches?year=" + year + "&team2=" + team
				+ "&page=1";
		return getGoals(team1URL, "team1goals") + getGoals(team2URL, "team2goals");
	}

	public static List<String> getUsernamesHelper(String endpoint) {
		List<String> usernames = new ArrayList<>();
		Map<Object, String> users = new HashMap<Object, String>();
		try {
			URL url = new URL(endpoint);
			HttpURLConnection uc = (HttpURLConnection) url.openConnection();
			if (uc.getResponseCode() == HttpURLConnection.HTTP_OK) {
				InputStream is = uc.getInputStream();
				BufferedReader br = new BufferedReader(new InputStreamReader(is, Charset.forName("UTF-8")));
				String line = "";
				String content = "";
				while ((line = br.readLine()) != null) {
					content = content + line;
				}

				String script = "Java.asJSONCompatible(" + content + ")";
				ScriptEngineManager sem = new ScriptEngineManager();
				ScriptEngine engine = sem.getEngineByName("javascript");
				Object result = engine.eval(script);
				Map contents = (Map) result;
				List<Object> array = (List<Object>) contents.get("data");
				for (Object o : array) {
					Map<Object, Object> map = (Map<Object, Object>) o;
						users.put(map.get("submission_count"),  (String) map.get("username"));
						usernames.add(map.get("submission_count")+":"+ (String) map.get("username"));
				}
			}
			//System.out.println(users);
		} catch (Exception er) {

		}
		return usernames;
	}
	public static List<String> getUsernames(int threshold) {
		List<String> u1 = getUsernamesHelper( "https://jsonmock.hackerrank.com/api/article_users/search?page=1");
		List<String> u2 = getUsernamesHelper( "https://jsonmock.hackerrank.com/api/article_users/search?page=2");
		List<String> tmp = new ArrayList();
		u1.addAll(u2);
		for(String u:u1) {
			String key = u.split(":")[0];
			String value = u.split(":")[1];
			if(Integer.parseInt(key)>threshold) {
				tmp.add(value);
			}
		}
		return tmp;
	}

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		System.out.println(getUsernames(10));
	}

}
`