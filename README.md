# icse-class6-history-civics
Enriched RAG datasets for ICSE Class 6 subjects. Each subject folder contains a complete chapter-level JSON dataset plus two RAG-ready CSV files (`rag.csv` and `enriched_rag.csv`) in a consistent schema.

## Subjects

| Subject | Folder | Chapters | Complete JSON | Enriched RAG CSV | RAG CSV |
|---------|--------|----------|---------------|------------------|---------|
| Physics | `physics/` | 6 | `icse_class6_physics_complete.json` | `icse_class6_physics_enriched_rag.csv` | `icse_class6_physics_rag.csv` |
| Chemistry | `chemistry/` | 6 | `icse_class6_chemistry_complete.json` | `icse_class6_chemistry_enriched_rag.csv` | `icse_class6_chemistry_rag.csv` |
| Biology | `biology/` | 6 | `icse_class6_biology_complete.json` | `icse_class6_biology_enriched_rag.csv` | `icse_class6_biology_rag.csv` |
| Mathematics | `mathematics/` | 22 | `icse_class6_mathematics_complete.json` | `icse_class6_mathematics_enriched_rag.csv` | `icse_class6_mathematics_rag.csv` |
| History & Civics | `history_civics/` | 8 | `icse_class6_history_civics_complete.json` | `icse_class6_history_civics_enriched_rag.csv` | `icse_class6_history_civics_rag.csv` |
| Geography | `geography/` | 6 | `icse_class6_geography_complete.json` | `icse_class6_geography_enriched_rag.csv` | `icse_class6_geography_rag.csv` |
| Computer Applications | `computer_applications/` | 8 | `icse_class6_computer_applications_complete.json` | `icse_class6_computer_applications_enriched_rag.csv` | `icse_class6_computer_applications_rag.csv` |
| General Knowledge | `general_knowledge/` | 8 | `icse_class6_general_knowledge_complete.json` | `icse_class6_general_knowledge_enriched_rag.csv` | `icse_class6_general_knowledge_rag.csv` |
| English | `english/` | 8 | `icse_class6_english_complete.json` | `icse_class6_english_enriched_rag.csv` | `icse_class6_english_rag.csv` |
| Hindi | `hindi/` | 8 | `icse_class6_hindi_complete.json` | `icse_class6_hindi_enriched_rag.csv` | `icse_class6_hindi_rag.csv` |
| Sanskrit | `sanskrit/` | 8 | `icse_class6_sanskrit_complete.json` | `icse_class6_sanskrit_enriched_rag.csv` | `icse_class6_sanskrit_rag.csv` |

## Data Format

Each subject's `complete.json` has the structure:
```json
{
  "metadata": { "board", "class", "subject", "textbook", "academic_year", "data_type", "total_chapters", "description", "enriched_topics_added", "enrichment_date" },
  "chapters": [
    {
      "id": 1,
      "title": "...",
      "definitions": { ... },
      "key_concepts": { ... },
      "formulas": { ... },
      "worked_examples": [ ... ],
      "exercises": [ { "question", "answer" } ],
      "key_facts": [ ... ],
      "enriched_topics": [ { "topic", "sub_topic", "detailed_content", "key_concepts", "formulas", "examples", "experiment" } ]
    }
  ]
}
```

Both CSVs share the schema: `chapter, topic, sub_topic, detailed_content, key_concepts, formulas, examples, experiment`.
- `rag.csv` — granular rows covering every definition, concept, formula, worked example, exercise, and key fact (ideal for retrieval).
- `enriched_rag.csv` — deeper conceptual rows from the `enriched_topics` section (ideal for deeper context).

## Mathematics Chapters (Selina Concise Mathematics - 6)
1. Number System (Estimation & Approximation)
2. Numbers in Indian and International Systems
3. Natural Numbers and Whole Numbers (Number Line & Patterns)
4. Negative Numbers and Integers
5. Sets
6. Fractions
7. Decimal Fractions
8. Playing with Numbers (H.C.F. and L.C.M.)
9. Ratio and Proportion (Unitary Method)
10. Percent (Percentage)
11. Idea of Speed, Distance and Time
12. Fundamental Concepts (Operations on Algebraic Expressions)
13. Framing Algebraic Expressions (Substitution & Linear Equations)
14. Fundamental Concepts (Angles and Their Properties)
15. Triangles (Types and Properties)
16. Quadrilateral
17. Circles
18. Symmetry
19. Constructions
20. Recognition of Solids
21. Perimeter and Area of Plane Figures
22. Data Handling (Mean and Median)

## Geography Themes (ICSE Geography - 6, Voyage / Ratna Sagar)
1. Representation of Geographical Features (Maps: scale, direction, symbols, types)
2. Landforms (Mountains, Plateaus, Plains, Valleys)
3. Water Bodies: Oceans, Seas, Lakes and Rivers
4. Agriculture (Subsistence & Commercial, Major Crops)
5. Minerals (Metallic & Non-Metallic, Fuels, Conservation)
6. Study of Continents: North America and South America

## Computer Applications Chapters (ICSE Computer Applications - 6, Voyage / Selina)
1. Categories of Computers and Computer Languages (types, generations, machine/assembly/high-level languages)
2. File Management: Organisation of Data (files, folders, operations, sorting, search)
3. Word Processor: Tabular Presentation (tables, rows, columns, cells, merge, format)
4. Word Processor: Mail Merge (main document, data source, merge fields, labels, directory)
5. Presentation Software: Visual Effects (slides, transitions, animations, media, action buttons)
6. Scratch Programming: Game Creation (sprites, blocks, scripts, loops, variables, game design)
7. HTML: An Introduction (tags, elements, headings, paragraphs, images, links, lists)
8. Internet: Online Surfing (search engines, email, e-commerce, blogging, cloud storage, cyber safety)

## General Knowledge Chapters (ICSE Class 6 General Knowledge)
1. Our Universe: Space and the Solar System (planets, moons, galaxies, stars, space exploration)
2. Science and Technology: Inventions and Discoveries (telephone, light bulb, penicillin, AI, robots, Indian scientists)
3. Indian Culture and Heritage (festivals, classical arts, national symbols, monuments, unity in diversity)
4. World Geography and Famous Landmarks (continents, oceans, mountains, rivers, deserts, Seven Wonders)
5. Sports and Games (Olympics, cricket, football, hockey, Indian sports legends, sports awards)
6. Famous Personalities and Awards (Nobel Prize, Bharat Ratna, Padma awards, Indian Nobel laureates)
7. Current Affairs and Environment (global warming, pollution, renewable energy, conservation, G20, Paris Agreement)
8. Brain Teasers and World Facts (world records, geography facts, human body, animals, riddles, trivia)

## English Chapters (ICSE Class 6 English Grammar & Composition)
1. Parts of Speech: The Noun (common, proper, collective, material, abstract; countable/uncountable; number, gender)
2. Parts of Speech: The Pronoun (personal, reflexive, demonstrative, interrogative, relative, indefinite, possessive)
3. Parts of Speech: The Verb and Tenses (action/linking/helping verbs; 12 tenses; subject-verb agreement; irregular verbs)
4. Parts of Speech: Adjectives, Adverbs, and Prepositions (types, comparison, adverb formation, prepositions of time/place)
5. Reading Comprehension and Story Writing (main idea, inference, summary, story elements, plot, character, setting)
6. Writing Skills: Letters, Notices, Emails, and Paragraphs (formal/informal letters, notice format, email, paragraph structure)
7. Literature: Poetry and Prose (stanza, rhyme, rhythm, imagery, simile, metaphor, personification, famous poets)
8. Vocabulary, Spelling, and Figures of Speech (affixes, synonyms/antonyms, homophones, idioms, figures of speech, spelling rules)

## Hindi Chapters (ICSE Hindi - 6, Medha / Malhar)

| # | Chapter Title | Topics Covered |
|---|---------------|----------------|
| 1 | व्‍याकरण: भाषा, वर्ण-विचार और शब्‍द-विचार | भाषा की परिभाषा, वर्ण-विचार (स्वर, व्यंजन, हलंत, मात्रा), शब्‍द-विचार (शब्‍द की परिभाषा, तत्सम-तदभव, पर्यायवाची, विलोम) |
| 2 | व्‍याकरण: संज्‍ा और सर्वनाम | संज्‍ा की परिभाषा, प्रकार (व्यक्ति/जाति/भाव/सामूहिक/वस्तु), लिंग, वचन; सर्वनाम के प्रकार (पुरुष, वचन, प्रश्नार्थी, आदर) |
| 3 | व्‍याकरण: विशेषण और क्रिया | विशेषण की परिभाषा, प्रकार (प्रकृति, प्रमाण, संख्‍या, संदर्भ); क्रिया की परिभाषा, प्रकार (अकम्‍पक, सकम्‍पक, संहत), काल |
| 4 | व्‍याकरण: विराम चिह्न, अलंकार और रस | विराम चिह्न (कमा, पूर्णविराम, दुगुना आदि); अलंकार (उपमा, रूपक, अनुराग आदि); रस (श्रंगार, वीर, करुण आदि) |
| 5 | साहित्‍य: गद्‍य (कहानी और स्‍मृति) | कहानी के तत्‍व (पात्र, प्लॉट, संस्‍थान), स्‍मृति-लेखन, कहानी-विश्लेषण, कथानक |
| 6 | साहित्‍य: कविता और रचना कौशल | कविता के प्रकार (छंद, अछंद, नज्‍म), कविता-विश्लेषण, कविता-रचना कौशल, छंद-विधान |
| 7 | रचना कौशल: पत्र-लेखन, अनुरोध पत्र, आवेदन पत्र | पत्र-लेखन के प्रकार (व्यक्तिगत, आधिकारिक), आवेदन-लेखन, अनुरोध-पत्र, स्‍थान/पता/समय |
| 8 | शब्‍द-भंडार, मुहावरे और लोक-कथाएँ | शब्‍द-भंडार विस्तार, मुहावरे और लोक-कथाएँ, एक-शब्‍द-प्रतिस्‍थापन, विलोम-शब्‍द |

## Sanskrit Chapters (NCERT Ruchira / ICSE Sanskrit - 6)

| # | Chapter Title | Topics Covered |
|---|---------------|----------------|
| 1 | वयं वर्णमालां पठामः (Vayam Varnamalaṃ Paṭhāmaḥ) | Sanskrit alphabet — 14 स्वर, 33 व्यञ्जन, कवर्ग-पवर्ग, ह्रस्व-दीर्घ, मात्रा, देवनागरी लिपि |
| 2 | संयुक्त-व्यञ्जनानि (Saṃyukta-Vyañjanāni) | Conjunct consonants — हलन्त, क्त/त्र/श्र/ज्ञ/क्ष, संधि, पदरचन |
| 3 | एषः कः? एषा का? एतत् किं? (Eṣaḥ Kaḥ? Eṣā Kā? Etat Kiṃ?) | Interrogative pronouns — कः/का/किं, सप्त-विभक्ति, लिङ्गानुसारः |
| 4 | अहं च त्वं च (Ahaṃ Ca Tvaṃ Ca) | Personal pronouns — उत्तम/मध्‍यम/प्रथम पुरुष, एक/द्वि/बहु वचन, सप्त-विभक्ति |
| 5 | सङ्ख्‍यागणनाननु सरल (Saṃkhyāgaṇanā Nanu Saralā) | Counting numbers — मूलसङ्ख्‍या, क्रमसङ्ख्‍या, दशकसङ्ख्‍या, आर्यभटः शून्‍यस्य आविष्‍कारकः |
| 6 | अहं प्रातः उत्‍थिष्‍ठामि (Ahaṃ Prātaḥ Uttiṣṭhāmi) | Daily routine & verbs — वत्तमान/भूत/भविष्‍यत् काल, पठामि/गच्छामि/पिबामि, आयुर्वेदस्य दिनचर्या |
| 7 | शूराः वयं धीराः वयं (Śūrāḥ Vayaṃ Dhīrāḥ Vayam) | Adjectives & character traits — शूरः/धीरः/सुन्दरः, सद्गुण/असद्गुण, सत्‍व-रज-तमगुण |
| 8 | बुद्धिः सार्वार्थसाधिका (Buddhiḥ Sarvārthasādhikā) | Philosophical verses — बुद्धिः/ज्ञानशक्तिः, श्लोक, दृष्‍टान्त, उपदेश, चाणक्यः/आर्यभटः |
