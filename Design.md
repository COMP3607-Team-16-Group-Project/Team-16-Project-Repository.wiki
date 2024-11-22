# __Documentation For chosen Design Patterns__
## __Chosen Design Patterns:__
* Strategy Pattern
* Composite Pattern
* Template Method Pattern.

## __Strategy Pattern__
The Strategy Pattern was applied in the Evaluation Interface and its concrete
classes implementations, where the Evaluation class defines the behavior of its concrete classes; NamingConvention, MethodBehavior and ClassRelationships

__Evaluation Interface:__
```
public interface Evaluation {
    int evaluate(File javaFile);
    String getFeedback();
}
```

__NamingConventionClass:__
```
public int evaluate(File javaFile) {
        
          //Initialize Variables:
        
        String fileName = javaFile.getName();
        
        
        if (Character.isUpperCase(fileName.charAt(0))) {
            feedback = "Naming convention passed.";
            return 10;
        } else {
            feedback = "File name should start with an uppercase letter.";
            return 5;
        }
        
    }
    
        //Getter Methods:
    
    @Override
    public String getFeedback() {
        return feedback;
    }
}
```

<i>NB. MethodBehavior and ClassRelationship follow the same logic with their own functions
he JavaFileEvaluator uses the Strategy Pattern by  creating a list of strategies and iterating over them to evaluate each file.</i>

__Code Snippet for JavaFileEvaluator Showing the use of the Strategy Pattern:__
```
public JavaFileEvaluator(List<File> javaFiles) {
        this.javaFiles = javaFiles;
        this.strategies = List.of(
                new NamingConvention(),
                new MethodBehavior(),
                new ClassRelationship()
        );
    }

    //Evaluate Method:
    public void evaluate() {
        for (File javaFile : javaFiles) {
            Map<String, Integer> strategyScores = new LinkedHashMap<>();
            for (Evaluation strategy : strategies) {
                int score = strategy.evaluate(javaFile);
                strategyScores.put(strategy.getClass().getSimpleName(), score);
                System.out.printf("[%s] %s: %d points%n", javaFile.getName(), strategy.getClass().getSimpleName(), score);
            }
            detailedResults.put(javaFile, strategyScores);
      }
}
```

__Benefits of Using Strategy Pattern:__
Offers Flexibility if needing additional evaluation criteria  which can be defined through the creation of new strategy classes without changes of existing code.
There is encapsulation with each of the strategies summing up its own reasoning and therefore makes the system maintainable.
Enables the expansion of support to Open Closed Principle by the ability to add new strategies while preserving previously developed ones.

## __Composite Pattern:__
The JavaFileEvaluator uses the Composite Pattern with the same strategies list which allows it to treat all strategies uniformly.Each strategy is invoked for every file, and the results are stored in a detailedResults map.

__Code Snippet from the JavaFileEvaluator:__
```
private final Map<File, Map<String, Integer>> detailedResults = new HashMap<>();

public void evaluate() {
        for (File javaFile : javaFiles) {
            Map<String, Integer> strategyScores = new LinkedHashMap<>();
            for (Evaluation strategy : strategies) {
                int score = strategy.evaluate(javaFile);
                strategyScores.put(strategy.getClass().getSimpleName(), score);
                System.out.printf("[%s] %s: %d points%n", javaFile.getName(), strategy.getClass().getSimpleName(), score);
            }
            detailedResults.put(javaFile, strategyScores);
        }
    }
```

__Benefits:__
It offers uniformity making iteration and evaluation much easier since all strategies are treated as components of the same type.
Creates simplified management that puts several assessments into a singular aggregate object.

## __Template Method Pattern:__
This Pattern was implemented in the project with each concrete class of the Evaluation interface implementing its own evaluate() method each containing their own unique logic.The evaluate() method in JavaFileEvaluator is the template that defines the sequence of operations. With each  specific operations (e.g., checking naming conventions, validating methods) are  implemented by the strategies.

__Code Snippet From the JavaFileEvaluator class:__
```
public void evaluate() {
        for (File javaFile : javaFiles) {
            Map<String, Integer> strategyScores = new LinkedHashMap<>();
            for (Evaluation strategy : strategies) {
                int score = strategy.evaluate(javaFile);
                strategyScores.put(strategy.getClass().getSimpleName(), score);
                System.out.printf("[%s] %s: %d points%n", javaFile.getName(), strategy.getClass().getSimpleName(), score);
            }
            detailedResults.put(javaFile, strategyScores);
        }
    }
```

__Benefits:__
Enables individual strategies to modify their behavior but does not affect the flow of evaluation.

## __Conformance to SOLID Principles__
The system was built with SOLID principles in mind and likely adheres to most if not all SOLID principles.
## __Class Diagram__
![Team 16's Class Diagram](https://imgur.com/a/GRwsBEi "Team 16's Class Diagram")
*Link to Image if Github refuses to load image: https://imgur.com/a/GRwsBEi
## __Class and Method Documentation__

### __SubmissionProcessor Class__
Written by Javonte Baldeo\
This class is responsible for processing a student’s submission in the form of a ZIP file. It extracts all the contents and collects .java files for further evaluation.

### __Methods:__
public void processSubmission(File assignmentFile) throws IOException
```
public void processSubmission(File assignmentFile) throws IOException {
        Path tempDir = Files.createTempDirectory("submission_");
        unzip(assignmentFile, tempDir.toFile());
        collectJavaFiles(tempDir.toFile());
    }
```
It is the initial stage that takes a ZIP file with submissions of the student as an input. This method actually coordinates the extraction and filtering process.

private void unzip(File assignmentFile, File targetDir) throws IOException
```
 private void unzip(File assignmentFile, File targetDir) throws IOException {
        try (ZipInputStream zis = new ZipInputStream(new FileInputStream(assignmentFile))) {
            ZipEntry entry;
            while ((entry = zis.getNextEntry()) != null) {
                File newFile = new File(targetDir, entry.getName());
                if (entry.isDirectory()) {
                    newFile.mkdirs();
                } else {
                    new File(newFile.getParent()).mkdirs();
                    try (FileOutputStream fos = new FileOutputStream(newFile)) {
                        byte[] buffer = new byte[1024];
                        int len;
                        while ((len = zis.read(buffer)) > 0) {
                            fos.write(buffer, 0, len);
                        }
                    }
                }
            }
        }
    }
```
This method is responsible for unzipping the contents of the provided ZIP file into a target directory.t uses ZipInputStream to read the ZIP file and extract each entry.If an entry is a directory, it creates the directory structure using mkdirs().

private void collectJavaFiles(File dir)
```
private void collectJavaFiles(File dir) {
        if (dir.isDirectory()) {
            for (File file : Objects.requireNonNull(dir.listFiles())) {
                if (file.isDirectory()) {
                    collectJavaFiles(file);
                } else if (file.getName().endsWith(".java")) {
                    javaFiles.add(file);
                }
            }
        }
    }
```
This method is responsible for finding and collecting all .java files from the extracted directory.It ensures that only .java files are processed by the evaluation logic, removing any irrelevant files.

public List<File> getJavaFiles()
```
public List<File> getJavaFiles() {
        return javaFiles;
    }
```
Getter method for JavaFiles

### __JavaFileEvaluator Class__ 
Written By Javonte Baldeo\
The JavaFileEvaluator class is the heart of the evaluation process. It coordinates the application of evaluation strategies to each .java file and stores the results.

###__Methods__
public void evaluate()
```
public void evaluate() {
        for (File javaFile : javaFiles) {
            Map<String, Integer> strategyScores = new LinkedHashMap<>();
            for (Evaluation strategy : strategies) {
                int score = strategy.evaluate(javaFile);
                strategyScores.put(strategy.getClass().getSimpleName(), score);
                System.out.printf("[%s] %s: %d points%n", javaFile.getName(), strategy.getClass().getSimpleName(), score);
            }
            detailedResults.put(javaFile, strategyScores);
        }
    }
```
Applies each evaluation strategy to the provided .java files and stores the results. It iterates through the list of Java files provided by the SubmissionProcessor. For each file, it applies each strategy and stores the scores of each strategy for each file in the detailedResults map.

public Map<File, Map<String, Integer>> getDetailedResults()
```
public Map<File, Map<String, Integer>> getDetailedResults() {
        return detailedResults;
    }
```
Getter Method for the Detailed Results Map.

### __Evaluation Interface__
The Evaluation interface defines the common behavior for all evaluation strategies in the system. With this interface, we can easily add new strategies without altering other parts of the application. It defines the Strategy Pattern, which allows the system to be flexible and extensible.Each concrete class will implement this method with its own logic for evaluating the file.

```
public interface Evaluation {
    int evaluate(File javaFile);
    String getFeedback();
}
```
String getFeedback()
Returns feedback as a string with the result of the evaluation. 

### __NamingConvention__
Written By Teal Trim\
The NamingConvention class is responsible for evaluating whether the Java files adhere to naming conventions, specifically whether the file names start with an uppercase letter.

public int evaluate(File javaFile)
```
public int evaluate(File javaFile) {
        //---------------------------------------------------------------------
        //Initialize Variables:
        //---------------------------------------------------------------------
        String fileName = javaFile.getName();
        //---------------------------------------------------------------------
        
        //---------------------------------------------------------------------
        //Check for proper naming:
        //---------------------------------------------------------------------
        if (Character.isUpperCase(fileName.charAt(0))) {
            feedback = "Naming convention passed.";
            return 10;
        } else {
            feedback = "File name should start with an uppercase letter.";
            return 5;
        }
        //---------------------------------------------------------------------
    }
```
Evaluates whether the Java file’s name adheres to the standard naming conventions. The file name is retrieved and checked using Character.isUpperCase(fileName.charAt(0)). If the name starts with an uppercase letter, it’s considered valid.
If the name is invalid, it returns a lower score (5), and if valid, it returns a perfect score (10).

 public String getFeedback()
```
 @Override
    public String getFeedback() {
        return feedback;
    }
```
Getter method for feedback.

### __MethodBehavior Class__
Written by Javonte Baldeo\
the MethodBehavior class evaluates whether the required methods are present in the Java file and checks that methods follow correct naming conventions.

public int evaluate(File javaFile)
```
@Override
    public int evaluate(File javaFile) {
        try {
            //-------------------------------------------------------------------------------------
            //Initialize Variables:
            //-------------------------------------------------------------------------------------
            List<String> lines = Files.readAllLines(javaFile.toPath());
            boolean hasRequiredMethod = false;
            boolean hasProperNaming = true;
            //-------------------------------------------------------------------------------------
            //Check for methods and proper naming:
            //-------------------------------------------------------------------------------------
            for (String line : lines) {
                // Example: Check for a specific required method
                if (line.contains("public String generateResponse")) {
                    hasRequiredMethod = true;
                }

                // Check for method naming convention
                if (line.matches(".*void [A-Z].*")) { // Improper method naming
                    hasProperNaming = false;
                }
            }
            //------------------------------------------------------------------------------------
            //Score Submission:
            //-------------------------------------------------------------------------------------
            if (!hasRequiredMethod) {
                feedback = "Missing required method: public String generateResponse.";
                return 5; // Deduct points for missing method
            }

            if (!hasProperNaming) {
                feedback = "Method names should start with a lowercase letter.";
                return 7; // Deduct points for naming issues
            }

            feedback = "Methods follow expected behaviors.";
            return 10; // Full points
            //-------------------------------------------------------------------------------------
        }
        //-----------------------------------------------------------------------------------------
        //Check for failure to read file:
        //-----------------------------------------------------------------------------------------
        catch (Exception e) {
            feedback = "Error reading file: " + e.getMessage();
            return 0; // No points if an error occurs
        }
        //-----------------------------------------------------------------------------------------
    }
```
Checks the file for the presence of required methods and whether methods are named according to Java conventions. It reads each line of the Java file to check for the presence of the required method. It also checks whether any methods start with an uppercase letter, which is against Java naming conventions. If the method is missing or the naming is incorrect, it provides feedback and a lower score.

public String getFeedback()
```
@Override
    public String getFeedback() {
        return feedback;
    }
```
Getter Method for Feedback

### __ClassRelationship Class__
Written By Teal Trim\
The ClassRelationship class evaluates whether the classes in the Java files adhere to the correct inheritance and interface implementation standards. It checks if classes are extending other classes or implementing required interfaces.

### __Methods__
 public int evaluate(File javaFile)
```
@Override
    public int evaluate(File javaFile){
        try{
            List<String> lines = Files.readAllLines(javaFile.toPath());
            boolean hasInheritance = false;
            boolean implementsInterface = false;

            for(String line : lines){
                // Check for inheritance (e.g., extends)
                if(line.contains("extends ")){
                    hasInheritance = true;
                }

                // Check for interface implementation (e.g., implements)
                if(line.contains("implements ")){
                    implementsInterface = true;
                }
            }

            if(!hasInheritance && !implementsInterface){
                feedback = "Class does not extend a parent class or implement an interface.";
                return 5; // Deduct points for missing relationships
            }

            if(hasInheritance && implementsInterface){
                feedback = "Class correctly extends a parent class and implements an interface.";
                return 10; // Full points
            }

            if(hasInheritance){
                feedback = "Class extends a parent class but does not implement an interface.";
                return 8; // Partial points
            }

            feedback = "Class implements an interface but does not extend a parent class.";
            return 7; // Partial points
        }catch(Exception e){
            feedback = "Error reading file: " + e.getMessage();
            return 0; // No points if an error occurs
        }
    }
```
This method checks for class relationships such as inheritance and interface implementation in the Java file. The method reads the content of the Java file and checks for the presence of keywords like extends and implements. It returns a score based on whether the class has the correct inheritance.

public String getFeedback()
```
@Override
    public String getFeedback(){
        return feedback;
    }
```
Getter method for feedback

### __PDFReportGenerator Class__
Written By Teal Trim and Javonte Baldeo\
The PDFReportGenerator class is responsible for generating a PDF report that contains the evaluation results for each file, providing detailed feedback for the student.

###__Methods__
public void generateReport(Map<File, Map<String, Integer>> results, String studentID, File outputDir) throws IOException
```
//Written By Javonte Baldeo
public void generateReport(Map<File, Map<String, Integer>> results, String studentID, File outputDir) throws IOException {
        //-----------------------------------------------------------------------------------------------------------------------
        //Initialize File variable:
        //-----------------------------------------------------------------------------------------------------------------------
        File pdfFile = new File(outputDir, studentID + "_Report.pdf");
        //-----------------------------------------------------------------------------------------------------------------------
        try (PDDocument document = new PDDocument()) {
            PDPage page = new PDPage();
            document.addPage(page);
            try (PDPageContentStream contentStream = new PDPageContentStream(document, page)) {
                contentStream.setFont(PDType1Font.HELVETICA, 12);
                contentStream.beginText();
                contentStream.setLeading(14.5f);
                contentStream.newLineAtOffset(50, 700);

                contentStream.showText("Evaluation Report for Student: " + studentID);
                contentStream.newLine();
                contentStream.newLine();

 //Written By Teal Trim
                for (Map.Entry<File, Map<String, Integer>> entry : results.entrySet()) {
                    contentStream.showText("File: " + entry.getKey().getName());
                    contentStream.newLine();

                    int totalScore = 0;
//written by Javonte Baldeo
                    for (Map.Entry<String, Integer> strategyScore : entry.getValue().entrySet()) {
                        contentStream.showText("  - " + strategyScore.getKey() + ": " + strategyScore.getValue() + " points");
                        contentStream.newLine();
                        totalScore += strategyScore.getValue();
                    }
                    contentStream.showText("  Total Score: " + totalScore + " points");
                    contentStream.newLine();
                    contentStream.newLine();
                }

                contentStream.endText();
            }
            document.save(pdfFile);
        }
    }
```

This method generates the PDF report based on the evaluation results. It creates a new PDF document and adds pages. As well as, iterates over the results, adding the student’s ID, file names, and their evaluation results.

### __App Class__
Written by Teal Trim\
The App class serves as the entry point for the application. It orchestrates the entire process of; handling submissions, evaluating Java files using the strategies, generating a detailed PDF report with the evaluation results.
This class ties together all the components of the system: SubmissionProcessor, JavaFileEvaluator, Evaluation, and PDFReportGenerator.

```
 public static void main(String[] args){
        try{
            //--------------------------------------------------------------------------------------------------------------
            // Set up input and output paths:
            //--------------------------------------------------------------------------------------------------------------
            File assignmentFile = new File("input\\Jane_Doe_816036030_A1.zip");//Define directory for input file.
            File outputDirectory = new File("output");//Create directory for output of reports.
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            //Make sure input zip file is present::
            //--------------------------------------------------------------------------------------------------------------
            if(!assignmentFile.exists()){
                System.out.println("Error: Submissions file not found. Exiting...");
                return;
            }
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            //Make sure output directory was created properly:
            //--------------------------------------------------------------------------------------------------------------
            if(!outputDirectory.exists() && !outputDirectory.mkdirs()){
                System.out.println("Error: Could not create output directory. Exiting...");
                return;
            }
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            //Extract the student ID from the file name:
            //--------------------------------------------------------------------------------------------------------------
            String fileName = assignmentFile.getName(); // Get the name of the ZIP file
            String studentID = fileName;
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            //Make sure student ID exists:
            //--------------------------------------------------------------------------------------------------------------
            if (studentID == null){
                System.out.println("Error: Could not extract student ID from file name. Exiting...");
                return;
            }
            //--------------------------------------------------------------------------------------------------------------




            //--------------------------------------------------------------------------------------------------------------
            //Step 1: Process the ZIP file to extract Java files:
            //--------------------------------------------------------------------------------------------------------------
            SubmissionProcessor subProcessor = new SubmissionProcessor();
            subProcessor.processSubmission(assignmentFile);
            System.out.println("Submissions processed successfully.");
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            // Step 2: Evaluate extracted Java files:
            //--------------------------------------------------------------------------------------------------------------
            JavaFileEvaluator evaluator = new JavaFileEvaluator(subProcessor.getJavaFiles());
            evaluator.evaluate();
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            // Step 3: Retrieve evaluation results:
            //--------------------------------------------------------------------------------------------------------------
            Map<File, Map<String, Integer>> detailedResults = evaluator.getDetailedResults();
            //--------------------------------------------------------------------------------------------------------------

            //--------------------------------------------------------------------------------------------------------------
            // Step 4: Generate a PDF report:
            //--------------------------------------------------------------------------------------------------------------
            PDFReportGenerator reportGenerator = new PDFReportGenerator();
            reportGenerator.generateReport(detailedResults, studentID, outputDirectory);
            System.out.println("Evaluation report generated successfully at: " + outputDirectory.getAbsolutePath());
            //--------------------------------------------------------------------------------------------------------------

        }
        //------------------------------------------------------------------------------------------------------------------
        //Check for failures in the process:
        //------------------------------------------------------------------------------------------------------------------
        catch (Exception e){
            System.err.println("An error occurred while processing submissions:");
            e.printStackTrace();
        }
    }
```

Test Classes documentation and their associated authors are detailed in Testing and Evaluation page.


