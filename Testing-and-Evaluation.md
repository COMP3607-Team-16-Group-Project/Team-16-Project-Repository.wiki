# **Testing Documentation**
## **AppTest.java:**
There was nothing worth testing in this module.
```
//-------------------------------
//AppTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-------------------------------
//Import Statements:
//-------------------------------
import junit.framework.Test;
import junit.framework.TestCase;
import junit.framework.TestSuite;
//-------------------------------

/**
 * Unit test for simple App.
 */

//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
public class AppTest 
    extends TestCase
{
    /**
     * Create the test case
     *
     * @param testName name of the test case
     */
    public AppTest( String testName )
    {
        super( testName );
    }

    /**
     * @return the suite of tests being tested
     */
    public static Test suite()
    {
        return new TestSuite( AppTest.class );
    }

    /**
     * Rigourous Test :-)
     */
    public void testApp()
    {
        assertTrue( true );
    }
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Teal
## **JavaFileEvaluatorTest.java:**
| <u>**Unit Test**</u> | <u>**Module Testsed**</u> | <u>**Result**</u> | <u>**Comments**</u> |
| ----------- | ----------- | ----------- | ----------- |
| testEvaluateFiles() | JavaFileEvaluator.evaluate | Passed | No Comments. |
```
//-------------------------------
//JavaFileEvaluatorTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-----------------------------------------------
//Import Statements:
//-----------------------------------------------
import org.junit.jupiter.api.*;
import java.io.File;
import java.util.*;
import static org.junit.jupiter.api.Assertions.*;
//-----------------------------------------------




//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
class JavaFileEvaluatorTest {
    //----------------------------------------------------------------------------------------------------------------------
    //Declare Copy of JavaFileEvaluator Class:
    //----------------------------------------------------------------------------------------------------------------------
    private JavaFileEvaluator evaluator;
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Create mock Java files for testing:
    //----------------------------------------------------------------------------------------------------------------------
    @BeforeEach
    void setUp() {
        List<File> javaFiles = List.of(
                new File("src/test/resources/ValidClass.java"),
                new File("src/test/resources/InvalidClass.java")
        );
        evaluator = new JavaFileEvaluator(javaFiles);
    }
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Unit Tests:
    //----------------------------------------------------------------------------------------------------------------------
    @Test
    void testEvaluateFiles() {
        evaluator.evaluate();
        Map<File, Map<String, Integer>> results = evaluator.getDetailedResults(); // Corrected type

        assertEquals(2, results.size(), "There should be two files evaluated.");
        assertTrue(results.containsKey(new File("src/test/resources/ValidClass.java")));
        assertTrue(results.containsKey(new File("src/test/resources/InvalidClass.java")));

        // Validate nested map structure
        for (Map.Entry<File, Map<String, Integer>> entry : results.entrySet()) {
            Map<String, Integer> strategyScores = entry.getValue();
            assertNotNull(strategyScores, "Strategy scores should not be null.");
            assertFalse(strategyScores.isEmpty(), "Each file should have scores for strategies.");
            for (Map.Entry<String, Integer> strategyEntry : strategyScores.entrySet()) {
                assertTrue(strategyEntry.getValue() >= 0, "Scores should be non-negative.");
            }
        }
    }
    //----------------------------------------------------------------------------------------------------------------------
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Teal
## **MethodBehaviourTest.java:**
| <u>**Unit Test**</u> | <u>**Module Testsed**</u> | <u>**Result**</u> | <u>**Comments**</u> |
| ----------- | ----------- | ----------- | ----------- |
| testEvaluateWithValidMethod() | MethodBehavior.evaluate | Failed | Initially passed but currently fails due to last minute project restructures. |
| testEvaluateWithInvalidMethod() | MethodBehavior.evaluate | Passed | No Comments. |
| testFeedbackGenerated() | MethodBehavior.evaluate | Passed | No Comments. |
```
//-------------------------------
//MethodBehaviorTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-----------------------------------------------
//Import Statements:
//-----------------------------------------------
import org.junit.jupiter.api.*;
import java.io.File;
import static org.junit.jupiter.api.Assertions.*;
//-----------------------------------------------




//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
class MethodBehaviorTest {
    //----------------------------------------------------------------------------------------------------------------------
    //Declare Copy of MethodBehavior Class:
    //----------------------------------------------------------------------------------------------------------------------
    private MethodBehavior strategy;
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Initialize Copy of MethodBehavior Class:
    //----------------------------------------------------------------------------------------------------------------------
    @BeforeEach
    void setUp() {
        strategy = new MethodBehavior();
    }
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Unit Tests:
    //----------------------------------------------------------------------------------------------------------------------
    @Test
    void testEvaluateWithValidMethod() {
        File validFile = new File("ValidClass.java"); // Pretend this file has valid methods.
        int score = strategy.evaluate(validFile);
        assertEquals(10, score); // Assuming full score is 10 for correct methods.
    }

    @Test
    void testEvaluateWithInvalidMethod() {
        File invalidFile = new File("InvalidClass.java"); // Pretend this file has method errors.
        int score = strategy.evaluate(invalidFile);
        assertTrue(score < 10); // Score should be reduced for invalid methods.
    }

    @Test
    void testFeedbackGenerated() {
        File invalidFile = new File("InvalidClass.java");
        strategy.evaluate(invalidFile);
        String feedback = strategy.getFeedback();
        assertNotNull(feedback);
        assertFalse(feedback.isEmpty());
    }
    //----------------------------------------------------------------------------------------------------------------------
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Javonte
## **NamingConventionTest.java:**
| <u>**Unit Test**</u> | <u>**Module Testsed**</u> | <u>**Result**</u> | <u>**Comments**</u> |
| ----------- | ----------- | ----------- | ----------- |
| testEvaluate() | NamingConvention.evaluate | Passed | No Comments. |
```
//-------------------------------
//NamingConventionTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-----------------------------------------------
//Import Statements:
//-----------------------------------------------
import org.junit.jupiter.api.*;
import java.io.File;
import static org.junit.jupiter.api.Assertions.*;
//-----------------------------------------------




//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
class NamingConventionTest {
    //----------------------------------------------------------------------------------------------------------------------
    //Unit Tests:
    //----------------------------------------------------------------------------------------------------------------------
    @Test
    void testEvaluate() {
        NamingConvention strategy = new NamingConvention();
        File testFile = new File("TestFile.java");
        assertEquals(10, strategy.evaluate(testFile));
    }
    //----------------------------------------------------------------------------------------------------------------------
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Teal
## **PDFReportGeneratorTest.java:**
| <u>**Unit Test**</u> | <u>**Module Testsed**</u> | <u>**Result**</u> | <u>**Comments**</u> |
| ----------- | ----------- | ----------- | ----------- |
| testGenerateReport() | PDFReportGenerator.generateReport | Passed | No Comments. |
```
//-------------------------------
//PDFReportGeneratorTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-----------------------------------------------
//Import Statements:
//-----------------------------------------------
import org.apache.pdfbox.pdmodel.PDDocument;
import org.junit.jupiter.api.*;
import java.io.File;
import java.util.*;
import static org.junit.jupiter.api.Assertions.*;
//-----------------------------------------------




//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
class PDFReportGeneratorTest {
    //----------------------------------------------------------------------------------------------------------------------
    //Declare Copies of PDFReportGenerator & File Class:
    //----------------------------------------------------------------------------------------------------------------------
    private PDFReportGenerator generator;
    private File outputDir;
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Initialize Copies of PDFReportGenerator & File Class:
    //----------------------------------------------------------------------------------------------------------------------
    @BeforeEach
    void setUp() {
        generator = new PDFReportGenerator();
        outputDir = new File("src/test/output");
        if (!outputDir.exists()) {
            assertTrue(outputDir.mkdirs());
        }
    }
    //----------------------------------------------------------------------------------------------------------------------




    //----------------------------------------------------------------------------------------------------------------------
    //Unit Tests:
    //----------------------------------------------------------------------------------------------------------------------
    @Test
    void testGenerateReport() throws Exception {
        // Prepare detailed results
        Map<File, Map<String, Integer>> results = new HashMap<>();
        results.put(
                new File("src/test/resources/ValidClass.java"),
                Map.of(
                        "NamingConvention", 10,
                        "MethodBehavior", 8,
                        "ClassRelationship", 10
                )
        );
        results.put(
                new File("src/test/resources/InvalidClass.java"),
                Map.of(
                        "NamingConvention", 6,
                        "MethodBehavior", 5,
                        "ClassRelationship", 7
                )
        );

        String studentID = "123456";
        generator.generateReport(results, studentID, outputDir);

        // Verify the report is generated
        File pdfFile = new File(outputDir, studentID + "_Report.pdf");
        assertTrue(pdfFile.exists(), "The PDF report should be generated.");

        // Validate basic properties of the PDF
        try (PDDocument document = PDDocument.load(pdfFile)) {
            assertEquals(1, document.getNumberOfPages(), "The PDF should have one page.");
        }
    }
    //----------------------------------------------------------------------------------------------------------------------
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Javonte
## **SubmissionProcessorTest.java:**
| <u>**Unit Test**</u> | <u>**Module Testsed**</u> | <u>**Result**</u> | <u>**Comments**</u> |
| ----------- | ----------- | ----------- | ----------- |
| testProcessSubmission() | SubmissionProcessor.getJavaFiles | Passed | Initially passed but currently fails due to last minute project restructures. |
```
//-------------------------------
//SubmissionProcessorTest Class:
//-------------------------------



//-------------------
//Maven Package Name:
//-------------------
package com.example;
//-------------------




//-----------------------------------------------
//Import Statements:
//-----------------------------------------------
import org.junit.jupiter.api.*;
import java.io.File;
import static org.junit.jupiter.api.Assertions.*;
//-----------------------------------------------




//--------------------------------------------------------------------------------------------------------------------------
//Class Body:
//--------------------------------------------------------------------------------------------------------------------------
class SubmissionProcessorTest {
    //----------------------------------------------------------------------------------------------------------------------
    //Unit Tests:
    //----------------------------------------------------------------------------------------------------------------------
    @Test
    void testProcessSubmission() throws Exception {
        SubmissionProcessor processor = new SubmissionProcessor();
        processor.processSubmission(new File("test_submission.zip"));
        assertFalse(processor.getJavaFiles().isEmpty());
    }
    //----------------------------------------------------------------------------------------------------------------------
}
//--------------------------------------------------------------------------------------------------------------------------
```
Author: Javonte
# **Demo Video Link**
* Link: https://youtu.be/qlwVezyDUxk?si=IUe71VB3tdI1ya-R
