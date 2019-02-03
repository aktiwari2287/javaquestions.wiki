/*
Given a String ex "abbbaab" remove all the consecutive chars having length move than 2 
ex abbbaab ->remove "bbb" ->aaab
aaab-> remove "aaa" -> b
Ans ->b
*/

package test;

import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.stream.Collectors;

public class StringProblem {

	static void removeStr(String str) {
		
		List<String> list=remove(str);
		int initialSize=list.size();
		Iterator<String> i=list.iterator();
		while(i.hasNext()) {
			if(i.next().length()>2) {
				i.remove();
			}
		}
		str=list.stream().collect(Collectors.joining());
		if(list.size()!=initialSize) {
			removeStr(str);
		}
		else
			System.out.println(str);
		
		
	}
	static List<String> remove(String str) {

		int start = -1;
		int end = 0;
		List<String> list=new LinkedList<>();	
		for (int i = 1; i < str.length();i++) {
			start=i-1;
			while(i<str.length() && (str.charAt(i - 1) == str.charAt(i))) {
				i++;
			}
			end=i;
			list.add(str.substring(start,end));
	
		}
		if(end+1==str.length()) {
			list.add(str.substring(end));
		}
		return list;
	}

	public static void main(String[] args) {
		removeStr("abbbbbbbccc");
	}

}
