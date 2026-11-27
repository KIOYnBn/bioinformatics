---
createdAt: 2026-11-27T07:51:26.443Z
updatedAt: 2026-11-27T07:51:36.496Z
lastViewedAt: 2026-11-27T07:51:26.443Z
field: 生物信息学基础
---
# 基因与测序及 GenBank 记录

## 1. 测序技术

- Sanger sequencing（桑格测序）
- 高通量测序

## 2. GenBank 记录字段速查

| 字段 | 含义 |
| --- | --- |
| LOCUS | 基因座名、序列长度、分子类型、拓扑类型、更新日期 |
| DEFINITION | 序列功能描述 |
| ACCESSION / VERSION | 检索号 / 版本号 |
| KEYWORDS | 搜索关键词 |
| SOURCE / ORGANISM | 所属物种 / 物种详细分类定义 |
| REFERENCE | 数据来源（文献）：AUTHORS、TITLE、JOURNAL、PUBMED |
| COMMENT | 注释 |
| FEATURES | 重要片段标注：source、regulatory、CDS、exon、mRNA、gene 等 |
| ORIGIN | 核酸序列 |

Features 中常见限定符（qualifier）：`/organism`、`/mol_type`、`/db_xref`、`/gene`、`/product`、`/protein_id`、`/codon_start`、`/transl_table`、`/translation`、`/note`、`/number` 等。

## 3. 原核生物记录示例（大肠杆菌 dUTPase 基因，X01714）

```text
LOCUS  X01714[基因座名]  1609 bp[序列长度]    DNA[分子类型] linear[拓扑类型]   BCT 23-OCT-2008[更新日期]
DEFINITION  E. coli dut gene for dUTPase (EC 3.6.1.23) (deoxyuridine
            5'-triphosphate nucleotidohydrolase).
ACCESSION   X01714[检索号]
VERSION     X01714.1[版本号]
KEYWORDS    dUTPase; unidentified reading frame.[搜索关键词]
SOURCE      Escherichia coli[所属物种]
  ORGANISM  [Escherichia coli](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=562)[物种详细定义]
            Bacteria; Pseudomonadati; Pseudomonadota; Gammaproteobacteria;
            Enterobacterales; Enterobacteriaceae; Escherichia.
REFERENCE   1  (bases 1 to 1609)[数据来源(文章)]
  AUTHORS   Lundberg,L.G., Thoresson,H.O., Karlstrom,O.H. and Nyman,P.O.
  TITLE     Nucleotide sequence of the structural gene for dUTPase of
            Escherichia coli K-12
  JOURNAL   EMBO J. 2 (6), 967-971 (1983)
   PUBMED   [6139280](https://www.ncbi.nlm.nih.gov/pubmed/6139280)
COMMENT     Data kindly reviewed (25-NOV-1985) by L. Lundberg.
FEATURES             Location/Qualifiers[重要片段标注]
     source[数据来源]          1..1609
                     /organism="Escherichia coli"
                     /mol_type="genomic DNA"
                     /db_xref="taxon:[562]
	 regulatory[调控区] 286..291
		 /regulatory_class="promoter"
		 /note="-35 region"
	 regulatory 310..316
		 /regulatory_class="promoter"
		 /note="-10 region"
	 misc_feature[混合内容] 322..324
		 /note="put. transcription start region"
	 regulatory 330..333
		 /regulatory_class="ribosome_binding_site"
		 /note="put. rRNA binding site"
	 CDS[编码区] 343..798
		 /note="unnamed protein product; dUTP-ase (aa 1-151)" [蛋白名称]
		 /codon_start=1 [起始位置]
		 /transl_table=11 [翻译密码本]
		 /protein_id="CAA25859.1" [蛋白数据库检索号]
		 /db_xref="GOA:P06968"
		 /db_xref="InterPro:IPR008180"
		 /db_xref="InterPro:IPR008181"
		 /db_xref="PDB:1DUD"
		 /db_xref="PDB:1DUP"
		 /db_xref="PDB:1EU5"
		 /db_xref="PDB:1EUW"
		 /db_xref="PDB:1RN8"
		 /db_xref="PDB:1RNJ"
		 /db_xref="PDB:1SEH"
		 /db_xref="PDB:1SYL"
		 /db_xref="PDB:2HR6"
		 /db_xref="PDB:2HRM"
		 /db_xref="UniProtKB/Swiss-Prot:P06968"
		 /translation="MKKIDVKILDPRVGKEFPLPTYATSGSAGLDLRACLNDAVELAP
		 GDTTLVPTGLAIHIADPSLAAMMLPRSGLGHKHGIVLGNLVGLIDSDYQGQLMISVWN
		 RGQDSFTIQPGERIAQMIFVPVVQAEFNLVEDFDATDRGEGGFGHSGRQ"
	 misc_feature 831..851
		 /note="put.stem-loop structure"
	 repeat_region 831..838
		 /note="inverted repeat A"
	 repeat_region 844..851
		 /note="inverted repeat A'"
	 misc_feature 866..893
		 /note="put. stem-loop structure"
	 repeat_region 866..872
		 /note="imp. inverted repeat B" repeat_region 888..893
		 /note="imp. inverted repeat B'"
	 regulatory 889..895
		 /regulatory_class="ribosome_binding_site"
		 /note="pot. rRNA binding site"
	 CDS 905..1540
		 /note="unnamed protein product; unidentified reading frame"
		 /codon_start=1 /transl_table=11
		 /protein_id="CAA25860.1"
		 /db_xref="GOA:P0C093"
		 /db_xref="InterPro:IPR001647"
		 /db_xref="InterPro:IPR009057"
		 /db_xref="InterPro:IPR011075"
		 /db_xref="InterPro:IPR015893"
		 /db_xref="UniProtKB/Swiss-Prot:P0C093"
		 /translation="MAEKQTAKRNRREEILQSLALMLESSDGSQRITTAKLAASVGVS
		 EAALYRHFPSKTRMFDSLIEFIEDSLITRINLILKDEKDTTARLRLIVLLLLGFGERN
		 PGLTRILTGHALMFEQDRLQGRINQLFERIEAQLRQVLREKRMREGEGYTTDETLLAS
		 QILAFCEGMLSRFVRSEFKYRPTDDFDARWPLIAASCSNMTPDDFSSGEFL"
ORIGIN[核酸序列]
        1 cagagaaaat caaaaagcag gccacgcagg gtgatgaatt aacaataaaa atggttaaaa
       61 accccgatat cgtcgcaggc gttgccgcac taaaagacca tcgaccctac gtcgttggat
      121 ttgccgccga aacaaataat gtggaagaat acgcccggca aaaacgtatc cgtaaaaacc
      181 ttgatctgat ctgcgcgaac gatgtttccc agccaactca aggatttaac agcgacaaca
      241 acgcattaca ccttttctgg caggacggag ataaagtctt accgcttgag cgcaaagagc
      301 tccttggcca attattactc gacgagatcg tgacccgtta tgatgaaaaa aatcgacgtt
      361 aagattctgg acccgcgcgt tgggaaggaa tttccgctcc cgacttatgc cacctctggc
      421 tctgccggac ttgacctgcg tgcctgtctc aacgacgccg tagaactggc tccgggtgac
      481 actacgctgg ttccgaccgg gctggcgatt catattgccg atccttcact ggcggcaatg
      541 atgctgccgc gctccggatt gggacataag cacggtatcg tgcttggtaa cctggtagga
      601 ttgatcgatt ctgactatca gggccagttg atgatttccg tgtggaaccg tggtcaggac
      661 agcttcacca ttcaacctgg cgaacgcatc gcccagatga tttttgttcc ggtagtacag
      721 gctgaattta atctggtgga agatttcgac gccaccgacc gcggtgaagg cggctttggt
      781 cactctggtc gtcagtaaca catacgcatc cgaataacgt cataacatag ccgcaaacat
      841 ttcgtttgcg gtcatagcgt gggtgccgcc tggcaagtgc ttattttcag gggtattttg
      901 taacatggca gaaaaacaaa ctgcgaaaag gaaccgtcgc gaggaaatac ttcagtctct
      961 ggcgctgatg ctggaatcca gcgatggaag ccaacgtatc acgacggcaa aactggccgc
     1021 ctctgtcggc gtttccgaag cggcactgta tcgccacttc cccagtaaga cccgcatgtt
     1081 cgatagcctg attgagttta tcgaagatag cctgattact cgcatcaacc tgattctgaa
     1141 agatgagaaa gacaccacag cgcgcctgcg tctgattgtg ttgctgcttc tcggttttgg
     1201 tgagcgtaat cctggcctga cccgcatcct cactggtcat gcgctaatgt ttgaacagga
     1261 tcgcctgcaa gggcgcatca accagctgtt cgagcgtatt gaagcgcagc tgcgccaggt
     1321 attgcgtgaa aagagaatgc gtgagggtga aggttacacc accgatgaaa ccctgctggc
     1381 aagccagatc ctggccttct gtgaaggtat gctgtcacgt tttgtccgca gcgaatttaa
     1441 ataccgcccg acggatgatt ttgacgcccg ctggccgcta attgcggcca gttgcagtaa
     1501 tatgacgccg gatgactttt catccggcga gtttctttaa acgccaaact cttcgcgata
     1561 ggccttaacc gccgccagat gttccgccat ttccggcttc tcttccagg
//
```

## 4. 真核生物记录示例一：人 dUTPase mRNA（U90223）

```text
LOCUS       HSU90223                 960 bp    mRNA    linear   PRI 03-JAN-1998
DEFINITION  Human deoxyuridine triphosphate nucleotidohydrolase precursor mRNA,
            nuclear gene encoding mitochondrial protein, complete cds.
ACCESSION   U90223
VERSION     U90223.1
KEYWORDS    .
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
REFERENCE   1  (bases 1 to 960)
  AUTHORS   Ladner,R.D. and Caradonna,S.J.
  TITLE     The Human dUTPase Gene Encodes Both Nuclear and Mitochondrial
            Isoforms: Differential Expression of the Isoforms and
            Characterization of a cDNA Encoding the Mitochondrial Species
  JOURNAL   Unpublished
REFERENCE   2  (bases 1 to 960)
  AUTHORS   Ladner,R.D. and Caradonna,S.J.
  TITLE     Direct Submission
  JOURNAL   Submitted (19-FEB-1997) Dept. of Molecular Biology, Univ. of Med.
            and Dent. of NJ-School of Osteopathic Medicine, 2 Medical Center
            Drive, Stratford, NJ 08084, USA
FEATURES             Location/Qualifiers
     source          1..960
                     /organism="Homo sapiens"
                     /mol_type="mRNA"
                     /db_xref="taxon:9606"
     CDS             63..821
                     /note="mitochondrial dUTPase isoform; DUT-M"
                     /codon_start=1
                     /product="deoxyuridine triphosphate nucleotidohydrolase
                     precursor"
                     /protein_id="AAB94642.1"
                     /translation="MTPLCPRPALCYHFLTSLLRSAMQNARGTAEGRSRGTLRARPAP
                     RPPAAQHGIPRPLSSAGRLSQGCRGASTVGAAGWKGELPKAGGSPAPGPETPAISPSK
                     RARPAEVGGMQLRFARLSEHATAPTRGSARAAGYDLYSAYDYTIPPMEKAVVKTDIQI
                     ALPSGCYGRVAPRSGLAAKHFIDVGAGVIDEDYRGNVGVVLFNFGKEKFEVKKGDRIA
                     QLICERIFYPEIEEVQALDDTERGSGGFGSTGKN"
     sig_peptide[信号肽序列]     63..269
                     /note="mitochondrial targeting presequence"
     mat_peptide[编码蛋白序列]     270..818
                     /product="deoxyuridine triphosphate nucleotidohydrolase"
ORIGIN
        1 ggtggaagcc tggcgcacgt ccggaggtgc cgaggaccca accagcccaa actctggggg
       61 aaatgactcc cctctgccct cgccccgcgc tctgctacca tttccttacg tctctgcttc
      121 gctcagcgat gcaaaacgcg cgaggcacgg cagagggccg aagccgcggt actctccggg
      181 ccaggcccgc ccctcggccg ccggcggcgc agcacgggat tccccggccg ctgtccagcg
      241 ctggccgcct gagccaaggc tgccgcggag ccagtacagt cggggccgct ggctggaagg
      301 gcgagcttcc taaggcgggg ggaagcccgg cgccggggcc ggagacaccc gccatttcac
      361 ccagtaagcg ggcccggcct gcggaggtgg gcggcatgca gctccgcttt gcccggctct
      421 ccgagcacgc cacggccccc acccggggct ccgcgcgcgc cgcgggctac gacctgtaca
      481 gtgcctatga ttacacaata ccacctatgg agaaagctgt tgtgaaaacg gacattcaga
      541 tagcgctccc ttctgggtgt tatggaagag tggctccacg gtcaggcttg gctgcaaaac
      601 actttattga tgtaggagct ggtgtcatag atgaagatta tagaggaaat gttggtgttg
      661 tactgtttaa ttttggcaaa gaaaagtttg aagtcaaaaa aggtgatcga attgcacagc
      721 tcatttgcga acggattttt tatccagaaa tagaagaagt tcaagccttg gatgacaccg
      781 aaaggggttc aggaggtttt ggttccactg gaaagaatta aaatttatgc caagaacaga
      841 aaacaagaag tcataccttt ttcttaaaaa aaaaaaaagt ttttgcttca agtgttttgg
      901 tgttttgcac ttctgtaaac ttactagctt taccttctaa aagtactgca ttttttactt
//
```

## 5. 真核生物记录示例二：人 DUT 基因组序列（AH005568，可变剪接）

```text
LOCUS       AH005568                5507 bp    DNA     linear   PRI 10-JUN-2016
DEFINITION  Homo sapiens dUTPase (DUT) gene, complete cds, alternatively
            spliced.
ACCESSION   AH005568 AF018429 AF018430 AF018431 AF018432
VERSION     AH005568.2
KEYWORDS    .
SOURCE      Homo sapiens (human)
  ORGANISM  Homo sapiens
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Homo.
REFERENCE   1  (bases 1 to 5507)
  AUTHORS   Pearlman,R.E.
  TITLE     Human genomic nuclear and mitochondria dUTPase gene
  JOURNAL   Unpublished
REFERENCE   2  (bases 1 to 5507)
  AUTHORS   Pearlman,R.E.
  TITLE     Direct Submission
  JOURNAL   Submitted (11-AUG-1997) Biology, York University, 4700 Keele St.,
            North York, ONT M3J 1P3, Canada
COMMENT     On or before Jun 10, 2016 this sequence version replaced
            AF018429.1, AF018430.1, AF018431.1, AF018432.1, AH005568.1.
FEATURES             Location/Qualifiers
     source          1..5507
                     /organism="Homo sapiens"
                     /mol_type="genomic DNA"
                     /db_xref="taxon:9606"
                     /map="15q15-q21.1"[表示该序列属于第15号染色体长臂q上的21.1条带]
     gene[拼出完整基因所需要的信息]            <1..>5236
                     /gene="DUT"[基因名字]
     mRNA[基因的外显子全部片段]            join(<282..561,1034..1172,2395..2486,3113..3157,
                     4447..4521,4673..4743,5180..>5236)
                     /gene="DUT"
                     /product="dUTPase"
                     /note="alternatively spliced; encodes mitochondrial form
                     of the protein"
     CDS             join(282..561,1034..1172,2395..2486,3113..3157,4447..4521,
                     4673..4743,5180..5236)
                     /gene="DUT"
                     /note="DUT-M; alternatively spliced; mitochondrial form of
                     the protein; similar to H. sapiens dUTPase encoded by
                     GenBank Accession Number U90224"
                     /codon_start=1
                     /product="dUTPase"
                     /protein_id="AAB71393.1"
                     /translation="MTPLCPRPALCYHFLTSLLRSAMQNARGTAEGRSRGTLRARPAP
                     RPPAAQHGIPRPLSSAGRLSQGCRGASTVGAAGWKGELPKAGGSPAPGPETPAISPSK
                     RARPAEVGGMQLRFARLSEHATAPTRGSARAAGYDLYSAYDYTIPPMEKAVVKTDIQI
                     ALPSGCYGRVAPRSGLAAKHFIDVGAGVIDEDYRGNVGVVLFNFGKEKFEVKKGDRIA
                     QLICERIFYPEIEEVQALDDTERGSGGFGSTGKN"
     exon            <282..561
                     /gene="DUT"
                     /note="exon used only in the mitochondrial form of the
                     protein"
                     /number=1
     protein_bind    898..903
                     /gene="DUT"
                     /bound_moiety="SP-1"
     protein_bind    935..943
                     /gene="DUT"
                     /bound_moiety="E2F"
     mRNA[去掉信号肽]            join(<1018..1172,2395..2486,3113..3157,4447..4521,
                     4673..4743,5180..>5236)
                     /gene="DUT"
                     /product="dUTPase"
                     /note="alternatively spliced; encodes nuclear form of the
                     protein"
     CDS             join(1018..1172,2395..2486,3113..3157,4447..4521,
                     4673..4743,5180..5236)
                     /gene="DUT"
                     /note="DUT-N; alternatively spliced; nuclear form of the
                     protein; similar to H. sapiens dUTPase encoded by GenBank
                     Accession Number U90224"
                     /codon_start=1
                     /product="dUTPase"
                     /protein_id="AAB71394.1"
                     /translation="MPCSEETPAISPSKRARPAEVGGMQLRFARLSEHATAPTRGSAR
                     AAGYDLYSAYDYTIPPMEKAVVKTDIQIALPSGCYGRVAPRSGLAAKHFIDVGAGVID
                     EDYRGNVGVVLFNFGKEKFEVKKGDRIAQLICERIFYPEIEEVQALDDTERGSGGFGS
                     TGKN"
     exon            <1018..1172
                     /gene="DUT"
                     /note="alternative exon used in nuclear form of the
                     protein"
                     /number=2
     exon            1034..1172
                     /gene="DUT"
                     /note="alternative exon used in mitochondrial form of the
                     protein"
                     /number=2
     gap             1736..1835
                     /estimated_length=unknown
     exon[外显子]            2395..2486
                     /gene="DUT"
                     /number=3
     gap             3013..3112
                     /estimated_length=unknown
     exon            3113..3157
                     /gene="DUT"
                     /number=4
     gap             3690..3789
                     /estimated_length=unknown
     exon            4447..4521
                     /gene="DUT"
                     /number=5
     exon            4673..4743
                     /gene="DUT"
                     /number=6
     exon            5180..5236
                     /gene="DUT"
                     /number=7
ORIGIN
        1 tcggaaaaat gggggccaga gcaaacaaga agagcgaaag caagagggct aggcagccag
       61 aggcggcagc aagactcaag acgccaacgg cgctgtttcc tggggcccca gggcttgcgc
      121 catccctggg ctgccggggc accgcctctc cacgcccctc gtccggcggc ggctgcgact
      181 gcttccgagg tcatgttccc aggacgggcg cgtcttcagg gtggaagcct ggcgcacgtc
      241 cggaggtgcc gaggacccaa ccagcccaaa ctctggggga aatgactccc ctctgccctc
      301 gccccgcgct ctgctaccat ttccttacgt ctctgcttcg ctcagcgatg caaaacgcgc
      361 gaggcacggc agagggccga agccgcggta ctctccgggc caggcccgcc cctcggccgc
      421 cggccgcgca gcacgggatt ccccggccgc tgtccagcgc tggccgcctg agccaaggct
      481 gccgcggagc cagtacagtc ggggccgctg gctggaaggg cgagcttcct aaggcggggg
      541 gaagcccggc gccggggccg ggtaggaaag gcgggggagg ggctccggcc gtctggaagg
      601 aatccaacgc ggcttgaggc tgtggggaag tagggtggcg agcggtcctt ctgcgcgcgg
      661 ggggccgggg gggtggggtg gtccattagg gtcccctggc gagggggcgg ctttctagtg
      721 tgtgaaggcg acgccctaga agctcccctt caaagttggc cccacgcgct gaatgtggaa
      781 agttgactgg gacccagtag tttcccatcc caaacctgct ttccgagaag ggcttcaaac
      841 ccaaaatgtg aatcccgcct cccctctcag ccagaactgt ggactcgtcc cggggagggg
      901 cggtgggtgg ggcggggctg gcgggaaatt tcggttttgg cgcgctccct gcggcgacgc
      961 tcatcgtgcg ctctcctctt cccccggtgg tctcctcgct cgccttctgg ctctgccatg
     1021 ccctgctctg aagagacacc cgccatttca cccagtaagc gggcccggcc tgcggaggtg
     1081 ggcggcatgc agctccgctt tgcccggctc tccgagcacg ccacggcccc cacccggggc
     1141 tccgcgcgcg ccgcgggcta cgacctgtac aggtgagcgg ggacctgccg gcgaggaggc
     1201 tgggaagggc cggccgtccg ctgccacagc tagaaacagt caccggagag atcacaggaa
     1261 cacactagct ataaatagga tttctgcctt tttcgtgttt aaaattttag ctttcatctt
     1321 tggcataaat taaatagaga tttgggcaaa gactgcagaa taagtaaaat agctatacgg
     1381 tgtctagcaa ggcgttactt tgcaacgttt attgtgccct tcctaaatag aagatagaga
     1441 ggaaggccca tggtggcttt cgaagtggcc cgagggtgat gctgtgctca atagaaaaac
     1501 caaggtgaga gcctagatgt gagcgtgaaa atacctaaga aggatgaacg aagatgcatc
     1561 tgccttaaaa agttatttct atacattcat ccggcccagg gcggaatttg agaagcatct
     1621 gaaaacgaag gcagactgcc tgtatctacc acactttcat ctctacagca cgttttactg
     1681 tactaaaact tcccgtatgc tgttgtatag tcctccacac atccctaact agatannnnn
     1741 nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn
     1801 nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnntccct aaatcaacac agatcatgtg
     1861 gaggaataaa atggggttaa tatatgtaaa accaattagg aaactgtttc tggggcaaca
     1921 cagtaaaggg cttattcaat ggataggcta gtattattag ttagtaattg ggcccttttt
     1981 ttctttgttt cttttcttca tttttttcct tttcaaacta tgggttgtaa agcatccacc
     2041 ttttgaaagt ttgcctttct gccctttcac gctgataagt acctcagttt ccaataaact
     2101 tttgttcagg ggcaaacatt tacaatgttg acatctcttc acaccaccaa aaatattcat
     2161 ggagaattat tttatctaaa gctgtctttt taataataaa atagccacct ctaccttctt
     2221 cataaacttt taagatgaat tggtaattca tcatagcaag gttgatttta gaaactaaag
     2281 ttgcattaat tcattaaata cactgaaagt aattttgtat gcttggtcac aaagaaaata
     2341 taaaaacaat tttataaata gatttgcagt tattttcttt caatattttc ttagtgccta
     2401 tgattacaca ataccaccta tggagaaagc tgttgtgaaa acggacattc agatagcgct
     2461 cccttctggg tgttatggaa gagtgggtaa gtcatttaag aaacaggtaa ctatttgtca
     2521 agttctcctt tgtgatagat tcttcatgtt tcatttgggg taataagcag gcaatattgc
     2581 ttgggctgtg tcctaaaaga agcaccattt gtgatagcaa atgcactctt tgaaaggctt
     2641 tatttacatc tctgctttgc ctctttttga cccttttatt tttctccttc ctcactggag
     2701 cttttaggct cacactggcc tagaaggctg ttctcagaac atggcatttt atattatgag
     2761 agtaaaactt ctgacctgtt ggtcccagaa tgtgtaagcc tacttaacct tttcttgttt
     2821 ggccatgggg tttagggtaa gggatactct tcagtgtttg tagaggcact gggaggaagc
     2881 taggacaaaa tggagttaca cgtcaacagg tttgattttt cctggaagcg aattcagtgt
     2941 ttaccagaca gttcctttgc agagcgttag ttcctttttg actacttcca agttaactta
     3001 aggaggcatg gannnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn
     3061 nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnctccacgg
     3121 tcaggcttgg ctgcaaaaca ctttattgat gtaggaggta atatatttcc ttttttattc
     3181 tgtaaatgtt tgcaagtatt tactttgtct ttaaaaggta atattcaaat gacagatttt
     3241 atttttaaga aaagaaaatg attagaggaa agcttgttat aataggagga aaagctttgt
     3301 ggttatttta agtaattata ttttgtttaa ctactaactt aatttttaaa ataatgatta
     3361 cctaattaat aatgacagat ttaatgatat aataattaag taattattta agcaacaaaa
     3421 gttctagaaa acacaggtct atcttgtaag aattttcttc ataagagagc tatctgtctt
     3481 tagcaaaatt taagaagaaa atctttccct gaagtcagga gagaaaacac ttttctctaa
     3541 atttgttaag acagtccctc tgtgttacct gtttcccctt tataataaag cctttctcat
     3601 gtttggtcct caaagttaac ccctacctcc tgttggtacc ctttcatgaa gaaccctcag
     3661 tgtccccccg gccaactaac ccctgatacn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn
     3721 nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn nnnnnnnnnn
     3781 nnnnnnnnnt cccccgggtc atattctaac agtatataca caaaaagtgt actcaggaag
     3841 cctatgtgct acagtctctg agaaccatgt ctaaggaagg atggtggttc agattaaaag
     3901 gagaggaaga ttatgaactg aaaaatacag ctcattttta gtgtaaaaat ggaatattct
     3961 aatatttgca agactgctgc ttaacaatgt cagcgttgat ttactccact gcagagcttt
     4021 aggctttttg acatttttat ttatgactca attgtatttc aatctgggta ttagcgggaa
     4081 gctgatacca ggaaaaacct ttaaaaccca aattgtaatt ttctcctagt ctttttggca
     4141 agtgtgccgt gggtagacag taggttggag atggccattg ctactgccag cttaaaatag
     4201 gaaatggtcg ccatttgata aagagtgaca ggttggaaaa ttaggacctg ttttctaaat
     4261 ttttatttgt attttagtaa tgtcatttct tggttttgag gctttacata gtaccagggc
     4321 aagattcact tattcaattg taagaataca aatctcagag ctacatgata atgattttga
     4381 gataatctta cacctctagt attccaatag caaaaattga gataatatta cttttctttt
     4441 ctctagctgg tgtcatagat gaagattata gaggaaatgt tggtgttgta ctgtttaatt
     4501 ttggcaaaga aaagtttgaa ggtatgttaa atatatacat tcacataatt ttagtgaatt
     4561 ttcagagtca tgtatgtgta aattaatatt gactccttta attctcattg aataagacag
     4621 gatatggcga atgtgtcagt aacgtcagta ataaactatt ctttctttga agtcaaaaaa
     4681 ggtgatcgaa ttgcacagct catttgcgaa cggatttttt atccagaaat agaagaagtt
     4741 caagtaagta ttacaaagga agatacagaa taagtaatat aacatcttaa gtgaagaaat
     4801 atatataatc ttgagaattt aatatgctgt ttgtaactaa atagtatata tgactaaact
     4861 tattttaagc aaatttaaaa tactagtttt agaatttctt taaatgtttt tcatgtagct
     4921 attatgtagt attactttgg ataataagtt atttaaacat actgtgaact tctaatattt
     4981 tattagaatt ttttaaagtt atccagtatt ctaatttatg gagcttttta gaatttaatt
     5041 ttctttctgt aatctccctt ttgaaaagat gatatagcaa gagtagaatt ctggctgtat
     5101 ttttcttagg agctggagag gaaaactgaa agatgctctt aaaaaaaact gtgaagctta
     5161 ctacctttct atctttcagg ccttggatga caccgaaagg ggttcaggag gttttggttc
     5221 cactggaaag aattaaaatt tatgccaaga acagaaaaca agaagtcata cctttttctt
     5281 aaaaaaaaaa aaaaagtttt tgcttcaagt gttttggtgt tttgcacttc tgtaaactta
     5341 ctagctttac cttctaaaag tactgcattt tttacttttt tttatgatca aggaaaagat
     5401 cattaaaaaa aaacacaaag aagtttttcc tttgtgttgg gatcaaaaga aactttgttt
     5461 tcccgcaatt gaagggttgt atgtaaatcg ccttgttgtg aaccaca
//
```
