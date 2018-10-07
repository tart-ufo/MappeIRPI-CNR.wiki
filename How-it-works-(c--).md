## Iniziamo dagli argomenti
**Usage: ./MappeIrpi DATE1 DATE2 CONFIGFILE  -v SPEED -f FORMAT -m MAPS**  
DATE1: La data dalla quale si vogliono iniziare a generare i file  
DATE2: La data fino alla quale quale si vogliono generare i file  
SPEED: i millisecondi tra un frame e l'altro  
FORMAT: formato di output, può essere .gif o .mp4 (scrivere anche il punto)  
MAPS: nomi delle mappe che si vogliono elaborare (es: c_3 c_6 cf_psm)  
  
  
## Il codice
Inizializza libvips e gdal
```
if (VIPS_INIT(argv[0]))
        vips_error_exit(NULL);
GDALAllRegister();
// Disable te libvips cache -- it won't help and will just burn memory.
vips_cache_set_max(0);
```
---
Dichiara tutte le variabili, passa inoltre il terzo argomento al construttore della classe che gestisce le preferenze
```
//load conf from the configuration file
preferences conf(argv[3]);

//takes the args and convert them to tm struct
tm startDate = toTmStruct(std::stringstream(argv[1]), conf.getDIR_FORMAT());
tm endDate = toTmStruct(std::stringstream(argv[2]), conf.getDIR_FORMAT());
int diffHours = (int) std::difftime(timegm(&endDate), timegm(&startDate)) / 3600;

GDALDataset *originalDataset;
GDALDataset *tempDataset;
//option for the apply color to the tif file and set the alpha
char *optionForDEM[] = {const_cast<char *>("-alpha"), nullptr};
GDALDEMProcessingOptions *options = GDALDEMProcessingOptionsNew(optionForDEM, nullptr);

//read background and overlay
VImage background = VImage::new_from_file(conf.getBACKGROUND());
VImage overlay = VImage::new_from_file(conf.getOVERLAY());
VImage marker = vips::VImage::new_from_file(conf.getMARKER());

std::vector<std::string> mapNames;
std::vector<std::string> colorFiles;
```
---
Gestisce le preferenze, leggendole dal file passato come argomento
```
preferences::preferences(std::string path) {
    std::string line;
    std::fstream configFile;
    configFile.open(path);
    /*
     * takes the values ​​from the configuration file a line yes and a no, for now according to this pre-established order
     */
    int c = 1;
    while (std::getline(configFile, line)) {
        if(c % 2 == 0){
            switch (c) {
                case 2:
                    TEMP_PATH = line;
                    break;
                case 4:
                    BASE_PATH = line;
                    break;
                case 6:
                    BACKGROUND = line;
                    break;
                case 8:
                    OVERLAY = line;
                    break;
                case 10:
                    MARKER = line;
                    break;
                case 12:
                    FONT = line;
                    break;
                case 14:
                    DIR_FORMAT = line;
                    break;
                case 16:
                    DATE_FORMAT = line;
            }
        }
        ++c;
    }
    configFile.close();
}
```  
legge il file riga per riga, ma salvando solo le righe pari (cioè se il resto della riga attuale diviso 2 è 0) inserisce nelle corrispettive variabili le path lette.
---
Controlla gli argomenti delle mappe, e li aggiunge al vector mapNames, dopodiché controlla se le ultime cifre sono numeri e li rimuove, così da poter aggiungere il suffisso "-colors" e trovare il file della scala dei colori.
```
for (int i = 9; i < argc; ++i) {
    std::string map(argv[i]);
    mapNames.push_back(map);
    // if the last character of the name is a number, to find the corresponding color file I have to delete it
    while (isdigit(*map.rbegin())) {
        map.pop_back();
    }
    map.append("-colors.txt");
    colorFiles.push_back(map);
}
```
---
crea la directory dove andranno i file dell'attuale richiesta
```
std::string dayDir(argv[1]);
dayDir.append(argv[2]);
fs::create_directory(fs::path(conf.getTEMP_PATH() + dayDir));
```
---
Crea alcune stringe di working 
```
std::string currentDir;
char timestampString[23];
time_t dateWip;
char dateString[12];
int gdalReturnCode;
std::string ffmpegCommand;
```