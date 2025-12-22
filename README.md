// ============================================
// 1. Main Application Class
// ============================================
// File: CurrencyConverterApplication.java
package com.converter.currency;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestTemplate;

@SpringBootApplication
public class CurrencyConverterApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(CurrencyConverterApplication.class, args);
    }
    
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}


// ============================================
// 2. Currency Model
// ============================================
// File: models/Currency.java
package com.converter.currency.models;

public class Currency {
    private String code;
    private String name;
    private String symbol;
    
    public Currency() {}
    
    public Currency(String code, String name, String symbol) {
        this.code = code;
        this.name = name;
        this.symbol = symbol;
    }
    
    // Getters and Setters
    public String getCode() { return code; }
    public void setCode(String code) { this.code = code; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getSymbol() { return symbol; }
    public void setSymbol(String symbol) { this.symbol = symbol; }
}


// ============================================
// 3. Conversion Request DTO
// ============================================
// File: models/ConversionRequest.java
package com.converter.currency.models;

import javax.validation.constraints.NotNull;
import javax.validation.constraints.Positive;

public class ConversionRequest {
    
    @NotNull(message = "From currency is required")
    private String fromCurrency;
    
    @NotNull(message = "To currency is required")
    private String toCurrency;
    
    @NotNull(message = "Amount is required")
    @Positive(message = "Amount must be positive")
    private Double amount;
    
    public ConversionRequest() {}
    
    public ConversionRequest(String fromCurrency, String toCurrency, Double amount) {
        this.fromCurrency = fromCurrency;
        this.toCurrency = toCurrency;
        this.amount = amount;
    }
    
    // Getters and Setters
    public String getFromCurrency() { return fromCurrency; }
    public void setFromCurrency(String fromCurrency) { 
        this.fromCurrency = fromCurrency; 
    }
    
    public String getToCurrency() { return toCurrency; }
    public void setToCurrency(String toCurrency) { 
        this.toCurrency = toCurrency; 
    }
    
    public Double getAmount() { return amount; }
    public void setAmount(Double amount) { this.amount = amount; }
}


// ============================================
// 4. Conversion Response DTO
// ============================================
// File: models/ConversionResponse.java
package com.converter.currency.models;

public class ConversionResponse {
    private String fromCurrency;
    private String toCurrency;
    private Double amount;
    private Double convertedAmount;
    private Double exchangeRate;
    private String timestamp;
    
    public ConversionResponse() {}
    
    public ConversionResponse(String fromCurrency, String toCurrency, 
                            Double amount, Double convertedAmount, 
                            Double exchangeRate, String timestamp) {
        this.fromCurrency = fromCurrency;
        this.toCurrency = toCurrency;
        this.amount = amount;
        this.convertedAmount = convertedAmount;
        this.exchangeRate = exchangeRate;
        this.timestamp = timestamp;
    }
    
    // Getters and Setters
    public String getFromCurrency() { return fromCurrency; }
    public void setFromCurrency(String fromCurrency) { 
        this.fromCurrency = fromCurrency; 
    }
    
    public String getToCurrency() { return toCurrency; }
    public void setToCurrency(String toCurrency) { 
        this.toCurrency = toCurrency; 
    }
    
    public Double getAmount() { return amount; }
    public void setAmount(Double amount) { this.amount = amount; }
    
    public Double getConvertedAmount() { return convertedAmount; }
    public void setConvertedAmount(Double convertedAmount) { 
        this.convertedAmount = convertedAmount; 
    }
    
    public Double getExchangeRate() { return exchangeRate; }
    public void setExchangeRate(Double exchangeRate) { 
        this.exchangeRate = exchangeRate; 
    }
    
    public String getTimestamp() { return timestamp; }
    public void setTimestamp(String timestamp) { 
        this.timestamp = timestamp; 
    }
}


// ============================================
// 5. Exchange Rate Response (External API)
// ============================================
// File: models/ExchangeRateResponse.java
package com.converter.currency.models;

import java.util.Map;

public class ExchangeRateResponse {
    private String base;
    private String date;
    private Map<String, Double> rates;
    
    public ExchangeRateResponse() {}
    
    // Getters and Setters
    public String getBase() { return base; }
    public void setBase(String base) { this.base = base; }
    
    public String getDate() { return date; }
    public void setDate(String date) { this.date = date; }
    
    public Map<String, Double> getRates() { return rates; }
    public void setRates(Map<String, Double> rates) { this.rates = rates; }
}


// ============================================
// 6. API Response Wrapper
// ============================================
// File: models/ApiResponse.java
package com.converter.currency.models;

public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;
    
    public ApiResponse() {}
    
    public ApiResponse(boolean success, String message, T data) {
        this.success = success;
        this.message = message;
        this.data = data;
    }
    
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(true, "Success", data);
    }
    
    public static <T> ApiResponse<T> success(String message, T data) {
        return new ApiResponse<>(true, message, data);
    }
    
    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, message, null);
    }
    
    // Getters and Setters
    public boolean isSuccess() { return success; }
    public void setSuccess(boolean success) { this.success = success; }
    
    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
    
    public T getData() { return data; }
    public void setData(T data) { this.data = data; }
}


// ============================================
// 7. Currency Service
// ============================================
// File: services/CurrencyService.java
package com.converter.currency.services;

import com.converter.currency.models.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

@Service
public class CurrencyService {
    
    @Autowired
    private RestTemplate restTemplate;
    
    private static final String API_URL = "https://api.exchangerate-api.com/v4/latest/";
    
    private static final Map<String, Currency> CURRENCIES = new HashMap<>();
    
    static {
        CURRENCIES.put("USD", new Currency("USD", "US Dollar", "$"));
        CURRENCIES.put("EUR", new Currency("EUR", "Euro", "€"));
        CURRENCIES.put("GBP", new Currency("GBP", "British Pound", "£"));
        CURRENCIES.put("JPY", new Currency("JPY", "Japanese Yen", "¥"));
        CURRENCIES.put("AUD", new Currency("AUD", "Australian Dollar", "A$"));
        CURRENCIES.put("CAD", new Currency("CAD", "Canadian Dollar", "C$"));
        CURRENCIES.put("CHF", new Currency("CHF", "Swiss Franc", "CHF"));
        CURRENCIES.put("CNY", new Currency("CNY", "Chinese Yuan", "¥"));
        CURRENCIES.put("INR", new Currency("INR", "Indian Rupee", "₹"));
        CURRENCIES.put("MXN", new Currency("MXN", "Mexican Peso", "$"));
        CURRENCIES.put("BRL", new Currency("BRL", "Brazilian Real", "R$"));
        CURRENCIES.put("ZAR", new Currency("ZAR", "South African Rand", "R"));
        CURRENCIES.put("KRW", new Currency("KRW", "South Korean Won", "₩"));
        CURRENCIES.put("SGD", new Currency("SGD", "Singapore Dollar", "S$"));
        CURRENCIES.put("NZD", new Currency("NZD", "New Zealand Dollar", "NZ$"));
    }
    
    public List<Currency> getAllCurrencies() {
        return new ArrayList<>(CURRENCIES.values());
    }
    
    public Currency getCurrency(String code) {
        return CURRENCIES.get(code.toUpperCase());
    }
    
    @Cacheable(value = "exchangeRates", key = "#baseCurrency")
    public ExchangeRateResponse getExchangeRates(String baseCurrency) {
        try {
            String url = API_URL + baseCurrency.toUpperCase();
            return restTemplate.getForObject(url, ExchangeRateResponse.class);
        } catch (Exception e) {
            throw new RuntimeException("Failed to fetch exchange rates: " + e.getMessage());
        }
    }
    
    public ConversionResponse convertCurrency(ConversionRequest request) {
        String from = request.getFromCurrency().toUpperCase();
        String to = request.getToCurrency().toUpperCase();
        Double amount = request.getAmount();
        
        // Validate currencies
        if (!CURRENCIES.containsKey(from)) {
            throw new IllegalArgumentException("Invalid source currency: " + from);
        }
        if (!CURRENCIES.containsKey(to)) {
            throw new IllegalArgumentException("Invalid target currency: " + to);
        }
        
        // Get exchange rates
        ExchangeRateResponse rateResponse = getExchangeRates(from);
        
        if (rateResponse == null || rateResponse.getRates() == null) {
            throw new RuntimeException("Unable to fetch exchange rates");
        }
        
        Double rate = rateResponse.getRates().get(to);
        if (rate == null) {
            throw new RuntimeException("Exchange rate not available for " + to);
        }
        
        Double convertedAmount = amount * rate;
        String timestamp = LocalDateTime.now()
            .format(DateTimeFormatter.ISO_LOCAL_DATE_TIME);
        
        return new ConversionResponse(from, to, amount, 
                                     convertedAmount, rate, timestamp);
    }
    
    public Map<String, Double> getMultipleRates(String baseCurrency, 
                                               List<String> targetCurrencies) {
        ExchangeRateResponse response = getExchangeRates(baseCurrency);
        Map<String, Double> rates = new HashMap<>();
        
        for (String target : targetCurrencies) {
            String targetUpper = target.toUpperCase();
            if (response.getRates().containsKey(targetUpper)) {
                rates.put(targetUpper, response.getRates().get(targetUpper));
            }
        }
        
        return rates;
    }
}


// ============================================
// 8. REST Controller
// ============================================
// File: controllers/CurrencyController.java
package com.converter.currency.controllers;

import com.converter.currency.models.*;
import com.converter.currency.services.CurrencyService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api/currency")
@CrossOrigin(origins = "*")
@Validated
public class CurrencyController {
    
    @Autowired
    private CurrencyService currencyService;
    
    @GetMapping("/currencies")
    public ResponseEntity<ApiResponse<List<Currency>>> getAllCurrencies() {
        try {
            List<Currency> currencies = currencyService.getAllCurrencies();
            return ResponseEntity.ok(ApiResponse.success(currencies));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Failed to fetch currencies: " + e.getMessage()));
        }
    }
    
    @GetMapping("/currency/{code}")
    public ResponseEntity<ApiResponse<Currency>> getCurrency(@PathVariable String code) {
        try {
            Currency currency = currencyService.getCurrency(code);
            if (currency == null) {
                return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body(ApiResponse.error("Currency not found: " + code));
            }
            return ResponseEntity.ok(ApiResponse.success(currency));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Error: " + e.getMessage()));
        }
    }
    
    @GetMapping("/rates/{baseCurrency}")
    public ResponseEntity<ApiResponse<ExchangeRateResponse>> getExchangeRates(
            @PathVariable String baseCurrency) {
        try {
            ExchangeRateResponse rates = currencyService.getExchangeRates(baseCurrency);
            return ResponseEntity.ok(ApiResponse.success(rates));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Failed to fetch rates: " + e.getMessage()));
        }
    }
    
    @PostMapping("/convert")
    public ResponseEntity<ApiResponse<ConversionResponse>> convertCurrency(
            @Valid @RequestBody ConversionRequest request) {
        try {
            ConversionResponse response = currencyService.convertCurrency(request);
            return ResponseEntity.ok(ApiResponse.success(
                "Conversion successful", response));
        } catch (IllegalArgumentException e) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(e.getMessage()));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Conversion failed: " + e.getMessage()));
        }
    }
    
    @GetMapping("/convert")
    public ResponseEntity<ApiResponse<ConversionResponse>> convertCurrencyGet(
            @RequestParam String from,
            @RequestParam String to,
            @RequestParam Double amount) {
        try {
            ConversionRequest request = new ConversionRequest(from, to, amount);
            ConversionResponse response = currencyService.convertCurrency(request);
            return ResponseEntity.ok(ApiResponse.success(
                "Conversion successful", response));
        } catch (IllegalArgumentException e) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(e.getMessage()));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Conversion failed: " + e.getMessage()));
        }
    }
    
    @PostMapping("/rates/multiple")
    public ResponseEntity<ApiResponse<Map<String, Double>>> getMultipleRates(
            @RequestParam String baseCurrency,
            @RequestBody List<String> targetCurrencies) {
        try {
            Map<String, Double> rates = currencyService.getMultipleRates(
                baseCurrency, targetCurrencies);
            return ResponseEntity.ok(ApiResponse.success(rates));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Failed to fetch rates: " + e.getMessage()));
        }
    }
    
    @GetMapping("/health")
    public ResponseEntity<ApiResponse<String>> healthCheck() {
        return ResponseEntity.ok(ApiResponse.success(
            "Currency Converter API is running", "OK"));
    }
}


// ============================================
// 9. Global Exception Handler
// ============================================
// File: exceptions/GlobalExceptionHandler.java
package com.converter.currency.exceptions;

import com.converter.currency.models.ApiResponse;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

import java.util.HashMap;
import java.util.Map;

@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Map<String, String>>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach((error) -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            errors.put(fieldName, errorMessage);
        });
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse.error("Validation failed"));
    }
    
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ApiResponse<String>> handleIllegalArgumentException(
            IllegalArgumentException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse.error(ex.getMessage()));
    }
    
    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ApiResponse<String>> handleRuntimeException(
            RuntimeException ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ApiResponse.error(ex.getMessage()));
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<String>> handleGenericException(
            Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ApiResponse.error("An unexpected error occurred: " + 
                                   ex.getMessage()));
    }
}


// ============================================
// 10. Application Properties
// ============================================
// File: application.properties
/*
# Server Configuration
server.port=8080
spring.application.name=currency-converter-api

# Cache Configuration
spring.cache.type=simple
spring.cache.cache-names=exchangeRates

# Logging
logging.level.root=INFO
logging.level.com.converter.currency=DEBUG

# CORS Configuration
spring.mvc.cors.allowed-origins=*
spring.mvc.cors.allowed-methods=GET,POST,PUT,DELETE,OPTIONS
spring.mvc.cors.allowed-headers=*
*/


// ============================================
// 11. Maven pom.xml
// ============================================
/*
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.14</version>
        <relativePath/>
    </parent>
    
    <groupId>com.converter</groupId>
    <artifactId>currency-converter-backend</artifactId>
    <version>1.0.0</version>
    <name>Currency Converter API</name>
    <description>Complete backend for currency converter</description>
    
    <properties>
        <java.version>11</java.version>
    </properties>
    
    <dependencies>
        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <!-- Spring Boot Validation -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        
        <!-- Spring Boot Cache -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-cache</artifactId>
        </dependency>
        
        <!-- Spring Boot DevTools (Optional) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        
        <!-- Lombok (Optional - for cleaner code) -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        
        <!-- Spring Boot Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
*/
