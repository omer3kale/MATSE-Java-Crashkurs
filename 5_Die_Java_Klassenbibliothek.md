# 5 Die Java-Klassenbibliothek

## Was ist die Java-Klassenbibliothek?

**Definition:** Die Java-Klassenbibliothek (Java Class Library/JCL) ist eine umfangreiche Sammlung von vorgefertigten Klassen und Methoden, die mit jeder Java-Installation mitgeliefert werden.

**Warum wichtig?**
- **Zeitersparnis:** Keine Neuprogrammierung von Standardfunktionen
- **Qualität:** Ausgiebig getestet und optimiert
- **Portabilität:** Funktioniert auf allen Java-Plattformen
- **Dokumentation:** Vollständig dokumentiert (JavaDoc)

## Überblick der wichtigsten Pakete

```java
// Grundlegende Klassen und Interfaces
import java.lang.*;      // String, Object, System (automatisch importiert)
import java.util.*;      // Collections, Lists, Maps, Scanner
import java.io.*;        // Datei- und Stream-Operationen
import java.nio.*;       // Moderne I/O-Operationen
import java.text.*;      // Formatierung von Zahlen, Daten
import java.time.*;      // Moderne Datum/Zeit-Klassen (seit Java 8)
import java.math.*;      // BigDecimal, BigInteger
import java.net.*;       // Netzwerk-Programmierung
import java.sql.*;       // Datenbank-Zugriff
import java.awt.*;       // GUI-Komponenten (Desktop)
import javax.swing.*;    // Erweiterte GUI-Komponenten

public class BiblioteksUeberblick {
    
    public static void demonstriereGrundlagen() {
        System.out.println("=== java.lang (automatisch verfügbar) ===");
        
        // String-Operationen
        String text = "Java Klassenbibliothek";
        System.out.println("Länge: " + text.length());
        System.out.println("Großbuchstaben: " + text.toUpperCase());
        System.out.println("Enthält 'Klassen': " + text.contains("Klassen"));
        
        // System-Informationen
        System.out.println("\nSystem-Eigenschaften:");
        System.out.println("Java Version: " + System.getProperty("java.version"));
        System.out.println("Betriebssystem: " + System.getProperty("os.name"));
        System.out.println("Benutzer: " + System.getProperty("user.name"));
        
        // Math-Operationen
        System.out.println("\nMath-Operationen:");
        System.out.println("Pi: " + Math.PI);
        System.out.println("Wurzel aus 16: " + Math.sqrt(16));
        System.out.println("Zufallszahl (0-100): " + (int)(Math.random() * 101));
    }
    
    public static void demonstriereCollections() {
        System.out.println("\n=== java.util (Collections) ===");
        
        // ArrayList
        java.util.List<String> liste = new java.util.ArrayList<>();
        liste.add("Erstes Element");
        liste.add("Zweites Element");
        liste.add("Drittes Element");
        System.out.println("ArrayList: " + liste);
        
        // HashMap
        java.util.Map<String, Integer> map = new java.util.HashMap<>();
        map.put("Alice", 25);
        map.put("Bob", 30);
        map.put("Charlie", 35);
        System.out.println("HashMap: " + map);
        
        // Set (eindeutige Elemente)
        java.util.Set<String> set = new java.util.HashSet<>();
        set.add("Apfel");
        set.add("Banane");
        set.add("Apfel");  // Duplikat wird ignoriert
        System.out.println("HashSet: " + set);
    }
    
    public static void demonstriereZeitOperationen() {
        System.out.println("\n=== java.time (Moderne Zeit-API) ===");
        
        // Aktuelles Datum und Zeit
        java.time.LocalDateTime jetzt = java.time.LocalDateTime.now();
        System.out.println("Jetzt: " + jetzt);
        
        // Spezifisches Datum
        java.time.LocalDate geburtstag = java.time.LocalDate.of(1995, 6, 15);
        System.out.println("Geburtstag: " + geburtstag);
        
        // Zeit-Berechnungen
        java.time.LocalDate morgen = java.time.LocalDate.now().plusDays(1);
        System.out.println("Morgen: " + morgen);
        
        // Formatierung
        java.time.format.DateTimeFormatter formatter = 
            java.time.format.DateTimeFormatter.ofPattern("dd.MM.yyyy");
        System.out.println("Formatiert: " + jetzt.format(formatter));
    }
    
    public static void main(String[] args) {
        demonstriereGrundlagen();
        demonstriereCollections();
        demonstriereZeitOperationen();
        
        System.out.println("\n=== Dokumentation ===");
        System.out.println("📚 Vollständige Java API Dokumentation:");
        System.out.println("   https://docs.oracle.com/en/java/javase/17/docs/api/");
        System.out.println("🔍 Wichtige Pakete zum Erkunden:");
        System.out.println("   - java.util: Collections, Scanner, Random");
        System.out.println("   - java.io: Datei-I/O, Streams");
        System.out.println("   - java.time: Datum und Zeit");
        System.out.println("   - java.math: Präzise Berechnungen");
        System.out.println("   - java.text: Formatierung");
    }
}
```

## Wichtige Design-Prinzipien der Java-Bibliothek

```java
import java.util.*;
import java.io.*;

public class DesignPrinzipien {
    
    // 1. Interface-basiertes Design
    public static void interfaceDesign() {
        System.out.println("=== Interface-basiertes Design ===");
        
        // Programmiere gegen Interface, nicht gegen Implementierung
        List<String> liste1 = new ArrayList<>();  // ✅ Gut
        List<String> liste2 = new LinkedList<>(); // ✅ Gut
        List<String> liste3 = new Vector<>();     // ✅ Gut
        
        // ArrayList liste = new ArrayList();     // ❌ Weniger flexibel
        
        System.out.println("Alle drei implementieren List<String>:");
        System.out.println("- ArrayList: " + liste1.getClass().getSimpleName());
        System.out.println("- LinkedList: " + liste2.getClass().getSimpleName());
        System.out.println("- Vector: " + liste3.getClass().getSimpleName());
        
        // Gleiche Methoden für alle
        liste1.add("Test");
        liste2.add("Test");
        liste3.add("Test");
        System.out.println("Alle haben add(), size(), etc.");
    }
    
    // 2. Konsistente Namenskonventionen
    public static void namenskonventionen() {
        System.out.println("\n=== Namenskonventionen ===");
        
        System.out.println("Getter/Setter Pattern:");
        java.util.Date datum = new java.util.Date();
        System.out.println("- getTime(): " + datum.getTime());
        
        System.out.println("\nBoolean-Methoden starten mit 'is' oder 'has':");
        List<String> liste = new ArrayList<>();
        System.out.println("- isEmpty(): " + liste.isEmpty());
        
        String text = "Hello";
        System.out.println("- contains(): " + text.contains("ell"));
        
        System.out.println("\nAction-Methoden sind Verben:");
        System.out.println("- add(), remove(), clear(), sort()");
    }
    
    // 3. Fail-Fast Prinzip
    public static void failFast() {
        System.out.println("\n=== Fail-Fast Prinzip ===");
        
        List<String> liste = new ArrayList<>();
        liste.add("A");
        liste.add("B");
        liste.add("C");
        
        try {
            // Iterator erstellen
            Iterator<String> iterator = liste.iterator();
            
            System.out.println("Durchlaufe Liste mit Iterator:");
            while (iterator.hasNext()) {
                String element = iterator.next();
                System.out.println("Element: " + element);
                
                if ("B".equals(element)) {
                    // Liste während Iteration ändern
                    liste.add("D");  // Wird ConcurrentModificationException werfen!
                }
            }
            
        } catch (ConcurrentModificationException e) {
            System.out.println("❌ Fail-Fast: " + e.getClass().getSimpleName());
            System.out.println("   → Liste wurde während Iteration geändert");
            System.out.println("   → Verhindert inkonsistente Zustände");
        }
    }
    
    // 4. Immutable Objekte wo möglich
    public static void immutability() {
        System.out.println("\n=== Immutability (Unveränderlichkeit) ===");
        
        // String ist immutable
        String original = "Hello";
        String geändert = original.toUpperCase();
        
        System.out.println("String-Immutability:");
        System.out.println("- Original: " + original);      // Bleibt "Hello"
        System.out.println("- Geändert: " + geändert);      // Neues Objekt "HELLO"
        System.out.println("- Gleiche Referenz? " + (original == geändert));  // false
        
        // Collections mit unveränderlichen Views
        List<String> veränderbar = new ArrayList<>();
        veränderbar.add("A");
        veränderbar.add("B");
        
        List<String> unveränderlich = Collections.unmodifiableList(veränderbar);
        System.out.println("\nUnveränderliche List-View:");
        System.out.println("- Inhalt: " + unveränderlich);
        
        try {
            unveränderlich.add("C");  // Wird Exception werfen
        } catch (UnsupportedOperationException e) {
            System.out.println("- add() nicht möglich: " + e.getClass().getSimpleName());
        }
    }
    
    // 5. Generics für Typsicherheit
    public static void generics() {
        System.out.println("\n=== Generics für Typsicherheit ===");
        
        // Ohne Generics (alt, unsicher)
        @SuppressWarnings("rawtypes")
        List ohneGenerics = new ArrayList();
        ohneGenerics.add("String");
        ohneGenerics.add(42);           // Verschiedene Typen möglich
        ohneGenerics.add(new Date());
        
        System.out.println("Ohne Generics (unsicher):");
        for (Object obj : ohneGenerics) {
            System.out.println("- " + obj.getClass().getSimpleName() + ": " + obj);
        }
        
        // Mit Generics (sicher)
        List<String> mitGenerics = new ArrayList<>();
        mitGenerics.add("String 1");
        mitGenerics.add("String 2");
        // mitGenerics.add(42);  // Compile-Fehler!
        
        System.out.println("\nMit Generics (typsicher):");
        for (String s : mitGenerics) {
            System.out.println("- String: " + s.toUpperCase());  // Keine Casts nötig
        }
    }
    
    public static void main(String[] args) {
        interfaceDesign();
        namenskonventionen();
        failFast();
        immutability();
        generics();
        
        System.out.println("\n=== Design-Prinzipien Zusammenfassung ===");
        System.out.println("1. 🎯 Interface-basiert: Flexibilität durch Abstraktion");
        System.out.println("2. 📝 Konsistente Namen: Vorhersagbare API");
        System.out.println("3. ⚡ Fail-Fast: Frühe Fehlererkennung");
        System.out.println("4. 🔒 Immutability: Thread-Sicherheit und Klarheit");
        System.out.println("5. 🔧 Generics: Compile-Zeit Typsicherheit");
    }
}
```

## Performance-Überlegungen

```java
import java.util.*;

public class PerformanceÜberlegungen {
    
    public static void stringOperationen() {
        System.out.println("=== String vs StringBuilder Performance ===");
        
        // Ineffizient: String-Konkatenation in Schleife
        long start = System.currentTimeMillis();
        String result1 = "";
        for (int i = 0; i < 1000; i++) {
            result1 += "Text " + i + " ";  // Erstellt jedes Mal neues String-Objekt!
        }
        long time1 = System.currentTimeMillis() - start;
        
        // Effizient: StringBuilder verwenden
        start = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 1000; i++) {
            sb.append("Text ").append(i).append(" ");
        }
        String result2 = sb.toString();
        long time2 = System.currentTimeMillis() - start;
        
        System.out.println("String-Konkatenation: " + time1 + "ms");
        System.out.println("StringBuilder: " + time2 + "ms");
        System.out.println("StringBuilder ist " + (time1 / (time2 + 1)) + "x schneller");
        System.out.println("Gleicher Inhalt? " + result1.equals(result2));
    }
    
    public static void collectionPerformance() {
        System.out.println("\n=== Collection Performance ===");
        
        int anzahl = 100000;
        
        // ArrayList vs LinkedList für verschiedene Operationen
        testListPerformance("ArrayList", new ArrayList<>(), anzahl);
        testListPerformance("LinkedList", new LinkedList<>(), anzahl);
        
        // HashMap vs TreeMap
        testMapPerformance("HashMap", new HashMap<>(), anzahl);
        testMapPerformance("TreeMap", new TreeMap<>(), anzahl);
    }
    
    private static void testListPerformance(String name, List<Integer> liste, int anzahl) {
        System.out.println("\n--- " + name + " Performance ---");
        
        // Hinzufügen am Ende
        long start = System.currentTimeMillis();
        for (int i = 0; i < anzahl; i++) {
            liste.add(i);
        }
        long addTime = System.currentTimeMillis() - start;
        
        // Zugriff auf zufällige Elemente
        Random random = new Random();
        start = System.currentTimeMillis();
        for (int i = 0; i < 10000; i++) {
            int index = random.nextInt(liste.size());
            liste.get(index);
        }
        long getTime = System.currentTimeMillis() - start;
        
        // Entfernen von Elementen am Anfang
        start = System.currentTimeMillis();
        for (int i = 0; i < Math.min(1000, liste.size()); i++) {
            liste.remove(0);
        }
        long removeTime = System.currentTimeMillis() - start;
        
        System.out.println("Add (" + anzahl + " Elemente): " + addTime + "ms");
        System.out.println("Get (10000 zufällige): " + getTime + "ms");
        System.out.println("Remove (1000 am Anfang): " + removeTime + "ms");
    }
    
    private static void testMapPerformance(String name, Map<Integer, String> map, int anzahl) {
        System.out.println("\n--- " + name + " Performance ---");
        
        // Hinzufügen
        long start = System.currentTimeMillis();
        for (int i = 0; i < anzahl; i++) {
            map.put(i, "Value " + i);
        }
        long putTime = System.currentTimeMillis() - start;
        
        // Lookup
        Random random = new Random();
        start = System.currentTimeMillis();
        for (int i = 0; i < 10000; i++) {
            int key = random.nextInt(anzahl);
            map.get(key);
        }
        long getTime = System.currentTimeMillis() - start;
        
        System.out.println("Put (" + anzahl + " Elemente): " + putTime + "ms");
        System.out.println("Get (10000 Lookups): " + getTime + "ms");
    }
    
    public static void speicherVerbrauch() {
        System.out.println("\n=== Speicher-Verbrauch ===");
        
        Runtime runtime = Runtime.getRuntime();
        
        // Speicher vor Objekterstellung
        System.gc();  // Garbage Collection anstoßen
        long vorher = runtime.totalMemory() - runtime.freeMemory();
        
        // Viele Objekte erstellen
        List<String> strings = new ArrayList<>();
        for (int i = 0; i < 100000; i++) {
            strings.add("String Nummer " + i);
        }
        
        // Speicher nach Objekterstellung
        long nachher = runtime.totalMemory() - runtime.freeMemory();
        long verbraucht = nachher - vorher;
        
        System.out.println("Speicher vorher: " + (vorher / 1024 / 1024) + " MB");
        System.out.println("Speicher nachher: " + (nachher / 1024 / 1024) + " MB");
        System.out.println("Verbraucht: " + (verbraucht / 1024 / 1024) + " MB");
        System.out.println("Pro String: ~" + (verbraucht / strings.size()) + " Bytes");
        
        // Speicher freigeben
        strings.clear();
        strings = null;
        System.gc();
        
        long aufgeräumt = runtime.totalMemory() - runtime.freeMemory();
        System.out.println("Nach Garbage Collection: " + (aufgeräumt / 1024 / 1024) + " MB");
    }
    
    public static void main(String[] args) {
        stringOperationen();
        collectionPerformance();
        speicherVerbrauch();
        
        System.out.println("\n=== Performance Best Practices ===");
        System.out.println("1. 📝 StringBuilder für String-Operationen in Schleifen");
        System.out.println("2. 📊 ArrayList für häufigen Zugriff via Index");
        System.out.println("3. 🔗 LinkedList für häufiges Einfügen/Entfernen");
        System.out.println("4. 🗂️ HashMap für schnelle Key-Value-Lookups");
        System.out.println("5. 🌳 TreeMap für sortierte Keys");
        System.out.println("6. 💾 Speicher-effiziente Collections wählen");
        System.out.println("7. 🗑️ Unnötige Objektreferenzen null setzen");
    }
}
```

## Zusammenfassung

**Die Java-Klassenbibliothek bietet:**

| Bereich | Wichtige Klassen | Verwendung |
|---------|------------------|------------|
| **Collections** | `ArrayList`, `HashMap`, `HashSet` | Datenstrukturen |
| **I/O** | `File`, `Scanner`, `BufferedReader` | Datei-/Stream-Operationen |
| **Zeit** | `LocalDateTime`, `DateTimeFormatter` | Datum/Zeit-Verarbeitung |
| **Text** | `String`, `StringBuilder`, `Pattern` | Text-Manipulation |
| **Math** | `Math`, `BigDecimal`, `Random` | Mathematische Operationen |
| **Utilities** | `Collections`, `Arrays`, `Objects` | Hilfsfunktionen |

**Vorteile der Standardbibliothek:**
- ✅ **Bewährt:** Millionenfach getestet in Production
- ✅ **Optimiert:** Performance-tuned von Java-Experten  
- ✅ **Dokumentiert:** Vollständige JavaDoc-Dokumentation
- ✅ **Kompatibel:** Läuft auf allen Java-Plattformen
- ✅ **Wartungsfrei:** Updates kommen mit Java-Updates

**Best Practice:** Immer erst schauen ob die Standardbibliothek bereits eine Lösung bietet, bevor man selbst implementiert!
