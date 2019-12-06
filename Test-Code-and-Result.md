## 테스트 코드 위치

![테스트 코드 위치](https://user-images.githubusercontent.com/47529632/70325063-749de800-1874-11ea-9623-7cb07133e6bb.PNG)

## Total Test Result

모든 unit test 정상적으로 동과한다.

![Total Test Result](https://user-images.githubusercontent.com/47529632/70300867-09382400-183c-11ea-8d5a-1cd020627c40.png)

## Unit Test for Pattern Improvement

### 수정한 `NodeTraversor` 위한 Unit Test

```java
@Test
    public void tailFirstPreorderFilterVisit() {
        Document doc = Jsoup.parse("<div><p>Hello</p></div><div>There</div>");
        final StringBuilder accum = new StringBuilder();
        NodeTraversor nodeTraversor = new TailFirstPreorderNodeTraversor();
        nodeTraversor.filter(new NodeFilter() {
            @Override
            public FilterResult head(Node node, int depth) {
                accum.append("<").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }

            @Override
            public FilterResult tail(Node node, int depth) {
                accum.append("</").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }
        }, doc.select("div"));
        assertEquals("</div></#text><#text><div></div></p></#text><#text><p><div>", accum.toString());
    }

    @Test
    public void tailFirstPreorderFilterSkipChildren() {
        Document doc = Jsoup.parse("<div><p>Hello</p></div><div>There</div>");
        final StringBuilder accum = new StringBuilder();
        NodeTraversor nodeTraversor = new TailFirstPreorderNodeTraversor();
        nodeTraversor.filter(new NodeFilter() {
            @Override
            public FilterResult head(Node node, int depth) {
                accum.append("<").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }

            @Override
            public FilterResult tail(Node node, int depth) {
                accum.append("</").append(node.nodeName()).append(">");
                // OMIT contents of p:
                return ("p".equals(node.nodeName())) ? FilterResult.SKIP_CHILDREN : FilterResult.CONTINUE;
            }
        }, doc.select("div"));
        assertEquals("</div></#text><#text><div></div></p><p><div>", accum.toString());
    }

    @Test
    public void tailFirstPreorderFilterSkipEntirely() {
        Document doc = Jsoup.parse("<div><p>Hello</p></div><div>There</div>");
        final StringBuilder accum = new StringBuilder();
        NodeTraversor nodeTraversor = new TailFirstPreorderNodeTraversor();
        nodeTraversor.filter(new NodeFilter() {
            @Override
            public FilterResult head(Node node, int depth) {
                accum.append("<").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }

            @Override
            public FilterResult tail(Node node, int depth) {
                // OMIT p:
                if ("p".equals(node.nodeName()))
                    return FilterResult.SKIP_ENTIRELY;
                accum.append("</").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }
        }, doc.select("div"));
        assertEquals("</div></#text><#text><div></div><div>", accum.toString());
    }

    @Test
    public void tailFirstPreorderFilterRemove() {
        Document doc = Jsoup.parse("<div><p>Hello</p></div><div>There be <b>bold</b></div>");
        NodeTraversor nodeTraversor = new TailFirstPreorderNodeTraversor();
        nodeTraversor.filter(new NodeFilter() {
            @Override
            public FilterResult head(Node node, int depth) {
                // Delete "p" in head:
                return ("p".equals(node.nodeName())) ? FilterResult.REMOVE : FilterResult.CONTINUE;
            }

            @Override
            public FilterResult tail(Node node, int depth) {
                // Delete "b" in tail:
                return ("b".equals(node.nodeName())) ? FilterResult.REMOVE : FilterResult.CONTINUE;
            }
        }, doc.select("div"));
        assertEquals("<div></div>\n<div>\n There be \n</div>", doc.select("body").html());
    }

    @Test
    public void tailFirstPreorderFilterStop() {
        Document doc = Jsoup.parse("<div><p>Hello</p></div><div>There</div>");
        final StringBuilder accum = new StringBuilder();
        NodeTraversor nodeTraversor = new TailFirstPreorderNodeTraversor();
        nodeTraversor.filter(new NodeFilter() {
            @Override
            public FilterResult head(Node node, int depth) {
                accum.append("<").append(node.nodeName()).append(">");
                return FilterResult.CONTINUE;
            }

            @Override
            public FilterResult tail(Node node, int depth) {
                accum.append("</").append(node.nodeName()).append(">");
                // Stop after p.
                return ("p".equals(node.nodeName())) ? FilterResult.STOP : FilterResult.CONTINUE;
            }
        }, doc.select("div"));
        assertEquals("</div></#text><#text><div></div></p>", accum.toString());
    }
```

**  Strategy Pattern 적용한 후 따라서 부분 test case를 수정한다. 해당 링크로 들어가서 잠시 기다리시면 해당 코드 부분으로 이동된다.

### src/test/java/org/jsoup/nodes/NodeTest.java

[NodeTest 수정사항 보기](https://github.com/JsoupMaster/jsoup/commit/fa0c345e728133dbd3d3716cc953b32f6594bf2a#diff-571ddc7ccfae46f8d5ad269dcc8b2503)

### src/test/java/org/jsoup/select/ElementsTest.java

[ElementsTest 수정사항 보기](https://github.com/JsoupMaster/jsoup/commit/fa0c345e728133dbd3d3716cc953b32f6594bf2a#diff-cac1f1d55b55a6198d3fc9a76bd48932)

### src/test/java/org/jsoup/select/SelectorTest.java

[SelectorTest 수정사항 보기](https://github.com/JsoupMaster/jsoup/commit/fa0c345e728133dbd3d3716cc953b32f6594bf2a#diff-019fca2647aaa8947a1b7d6a55d4e174)

### src/test/java/org/jsoup/select/TraversorTest.java

[TraversorTest 수정사항 보기](https://github.com/JsoupMaster/jsoup/commit/fa0c345e728133dbd3d3716cc953b32f6594bf2a#diff-7fb207a9cbf81cc66e80967685c5aa36)

한편, TraversorTest의 경우 현재 Test Case의 이름을 바꾸었다.

[TraversorTest Test Case 이름 수정사항 보기](https://github.com/JsoupMaster/jsoup/commit/29564ba674d09a22a5ffe297f72cb96e6516165c#diff-7fb207a9cbf81cc66e80967685c5aa36)

## Unit test for Extension

### `DownloaderFactoryTest` Unit Test

``` java
package org.jsoup.downloader;

import org.junit.Test;
import static org.junit.Assert.assertEquals;

public class DownloaderFactoryTest {

    @Test
    public void testCreateUrlDownloader() {
        DownloaderFactory df = new DownloaderFactory();
        assertEquals(true, df.create("UrlsDownloader") instanceof UrlsDownloader);
    }

    @Test
    public void testCreateImageDownloader() {
        DownloaderFactory df = new DownloaderFactory();
        assertEquals(true, df.create("ImageDownloader") instanceof ImageDownloader);
    }

    @Test
    public void testCreateHtmlDownloader() {
        DownloaderFactory df = new DownloaderFactory();
        assertEquals(true, df.create("HtmlDownloader") instanceof HtmlDownloader);
    }

}
```

### `UrlsDownloader` Unit Test

```java
package org.jsoup.downloader;

import static org.junit.Assert.*;

import org.junit.Test;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;

public class DownloaderTest {

	String testUrl = "https://raw.githubusercontent.com/JsoupMaster/jsoup/master/src/main/javadoc/overview.html";
	String storePath = System.getProperty("user.dir") + "/download/";

	@Test
	public void testUrlsDownloader() {
        File file = new File(storePath);
        file.mkdir();

		Downloader downloader = new UrlsDownloader();
		downloader.download(testUrl, storePath  + "urls.txt");

		try {
			InputStream in = new FileInputStream(storePath  + "urls.txt");
			try {
				String urls = new String(in.readAllBytes());
				assertTrue(urls.equalsIgnoreCase(
						"http://whatwg.org/html\n" +
						"http://jonathanhedley.com/\n" +
						"https://jsoup.org/\n"));

			} catch (IOException e) {
				fail("file is not readable.");
			}
		} catch (FileNotFoundException e) {
			fail("file is not found.");
		}

		file = new File(storePath  + "urls.txt");
		file.delete();

        file = new File(storePath);
		file.delete();
	}
}
```

<img width="630" alt="All unit tests result(gw)" src="https://user-images.githubusercontent.com/47529632/70314702-60012600-185b-11ea-834a-b2ad35b82083.png">

### Example Code for Other `Downloader`

`ImageDownloader`, `HtmlDownloader`는 unit test를 동해 확인하기 워려워서 실제 download내용으로 제시한다.

<img width="574" alt="Downloader Example code" src="https://user-images.githubusercontent.com/47529632/70314697-5f688f80-185b-11ea-8c64-4d9c0370dc3e.png">

## Downloaded images

<img width="699" alt="downloaded images" src="https://user-images.githubusercontent.com/47529632/70314695-5f688f80-185b-11ea-9fa3-64d5b194342e.png">

#### Downloaded URLs

<img width="620" alt="downloaded urls" src="https://user-images.githubusercontent.com/47529632/70314696-5f688f80-185b-11ea-8d5f-1438c9300b91.png">

#### Downloaded HTML files

<img width="681" alt="downloaded html files" src="https://user-images.githubusercontent.com/47529632/70314694-5f688f80-185b-11ea-8260-aa1cf04e8ab1.png">

