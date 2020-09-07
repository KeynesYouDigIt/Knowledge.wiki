## Setup

* Start new project with [Initializr](https://start.spring.io/)
  * Make sure you add the Spring Web dependency for REST apps

## Layout

* App files are in `src/main/java/com/example/project/`
* By default, Maven compiles sources from `src/main/java`

## Controllers

* Annotate with `@RestController` - Tells Spring to render the resulting string back to the caller
* `@RequestMapping("/path")` - Routing information for methods

```java
package com.example.demo;

import java.util.concurrent.atomic.AtomicLong;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class GreetingController {

	private static final String template = "Hello, %s!";
	private final AtomicLong counter = new AtomicLong();

	@GetMapping("/greeting")
	public Greeting greeting(@RequestParam(value = "name", defaultValue = "World") String name) {
		return new Greeting(counter.incrementAndGet(), String.format(template, name));
	}
}

```

## Running The Server

With Maven: `./mvnw spring-boot:run` (runs on 8080)

## Building

* `./mvnw package` builds the app into a `.jar` file in the `/target` folder
