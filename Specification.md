# Terminology

# Grammar

    ID => [a-zA-Z_+][a-zA-Z0-9]*
          ID . ID

    header => ID {
              ID 'id' = NUMBER {

    type=> int
            float
            int
            double
            short
            string
            static_string [ NUMBER ]
            abstract(TYPE)
            array(TYPE)
            array(ITERNAME, TYPE)
            iter(TYPE)
            iter(ITERNAME, TYPE)
            ID

    field => ID : TYPE
             ID : TYPE | JSCODE
    
    fieldlist => field ;
                 fieldlist field ;
               
    STRUCT => header fieldlist }
