# Warnings Handler

## Metadata
- **Plik źródłowy:** `Warnings`
- **Typ:** C#
- **Kategoria:** Obsługa Błędów
- **Numer:** 30

## Opis

Handler ostrzeżeń Revit implementujący IFailuresPreprocessor do automatycznego usuwania specyficznych warningów.

## Główne komponenty i funkcje

### Metody

- `PreprocessFailures()` - metoda do wykonania operacji
- `MakeLines()` - metoda do wykonania operacji

### Klasy

- `MyFailureHandler` - klasa implementująca funkcjonalność

## Użyte klasy i interfejsy

### Klasy Revit API
- `Document`
- `Element`
- `ElementId`
- `Line`
- `TaskDialog`
- `Transaction`
- `UIDocument`
- `XYZ`

### Klasy własne
- `MyFailureHandler`

### Implementowane interfejsy
- `IFailuresPreprocessor`

## Namespaces

```csharp
// Brak using statements
```

## Parametry i wartości zwracane

Brak formalnych parametrów wejściowych/wyjściowych.

## Przypadki użycia

1. Automatyczne czyszczenie powtarzalnych ostrzeżeń
2. Filtrowanie warningów w batch processing
3. Kontrola jakości modelu

## Szczegóły implementacji

### Zarządzanie transakcjami
Skrypt używa transakcji do modyfikacji dokumentu Revit:
```csharp
using (Transaction t = new Transaction(doc, "Nazwa transakcji"))
{
    t.Start();
    // Operacje modyfikujące dokument
    t.Commit();
}
```

### Operacje geometryczne
Implementuje zaawansowane operacje na geometrii:
- Obliczenia wektorowe (XYZ)
- Tworzenie i manipulacja krzywymi
- Operacje na bryłach (Solid)

### Interakcja z użytkownikiem
Wykorzystuje elementy UI do komunikacji:
- `TaskDialog` dla komunikatów
- `PickObject` dla selekcji elementów
- Formularze Windows Forms dla złożonych input'ów


## Najlepsze praktyki

1. **Zarządzanie transakcjami**: Zawsze zamykaj transakcje w blokach `using`
2. **Obsługa błędów**: Używaj try-catch dla operacji mogących zakończyć się niepowodzeniem
3. **Walidacja input'u**: Sprawdzaj dane wprowadzone przez użytkownika
5. **Dokumentacja kodu**: Komentuj nieoczywiste logiki biznesowe
6. **Testowanie**: Testuj na różnych wersjach Revit i typach projektów

## Powiązane rozszerzenia i narzędzia

### Narzędzia deweloperskie
- **RevitLookup** - inspekcja elementów i ich właściwości
- **Revit Python Shell** - interaktywne testowanie API
- **pyRevit** - framework do rozwijania narzędzi w Pythonie

### Biblioteki pomocnicze
- **RevitAPI.dll** - główna biblioteka Revit API
- **RevitAPIUI.dll** - komponenty interfejsu użytkownika

## Uwagi i ostrzeżenia

⚠ **Operacje usuwania są nieodwracalne** - zawsze twórz backup przed testowaniem
⚠ **Transakcje muszą być zakończone** - niezakończone transakcje mogą zablokować dokument
⚠ **Wątkowość UI** - operacje UI muszą być wykonywane w głównym wątku Revit

## Kod źródłowy

```csharp
public class MyFailureHandler : IFailuresPreprocessor
        {
            public FailureProcessingResult PreprocessFailures(FailuresAccessor failuresAccessor)
            {
            
            	Document doc = failuresAccessor.GetDocument();
                foreach (FailureMessageAccessor failureMessageAccessor in failuresAccessor.GetFailureMessages())
                {
                	FailureDefinitionId failId = failureMessageAccessor.GetFailureDefinitionId();
                	if (failId == BuiltInFailures.InaccurateFailures.InaccurateGrid)
                	{
                		failuresAccessor.DeleteWarning(failureMessageAccessor);
                	}
                	
//                	foreach (ElementId elementId in failureMessageAccessor.GetFailingElementIds())
//                	{
//                		Element e = doc.GetElement(elementId);
//                		TaskDialog.Show("Error",e.Name);
//                	}
                }
                return FailureProcessingResult.Continue;
            }
        }
		
		
		
		public void MakeLines()
		{
			Document doc = this.ActiveUIDocument.Document;
			using (Transaction t = new Transaction(doc, "Make Lines"))
			{
				t.Start();
			    FailureHandlingOptions failOpt = t.GetFailureHandlingOptions();
                failOpt.SetFailuresPreprocessor(new MyFailureHandler());
                t.SetFailureHandlingOptions(failOpt);
				MakeLine(doc, new XYZ(10,0,0), new XYZ(10.00001,20,0));
				t.Commit();
			}
		}
```

---

**Data aktualizacji:** 2025-11-12
**Wersja dokumentacji:** 1.0
