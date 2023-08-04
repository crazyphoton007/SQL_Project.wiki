my_ref <- rbind(data.table(c=c('stage','stage','stage','stage','stage','stage','stage','stage','stage','stage','stage'),
                           k=c('Pre-Screening','Screening 0','Screening 1','Screening 2','Pre-Commercial 0','Pre-Commercial 1','Pre-Commercial 2','Pre-Commercial 2.5','Pre-Commercial 3','Pre-Commercial 4','Commercial'),
                           v=c('PSC','SC0','SC1','SC2','PS0','PS1','PS2','PS2.5','PS3','PS4','CM'),
                           # v=c('PSC','S0','S1','S2','P0','P1','P2','P2.5','P3','P4','CM'),
                           r=1:11
),
data.table(c=c('regional_hub','regional_hub','regional_hub','regional_hub','regional_hub'),
           k=c('Asia Pacific','Europe Middle East Africa','Latin America','North America','South America'),
           v=c('AP','EMEA','LA','NA','SA'), # South America may not be needed
           r=1:5
),
data.table(c=c('answermethod','answermethod','answermethod','answermethod','answermethod'),
           k=c('Predicted','System Calculated','equipment Generated','Image Analysis Generated','User Collected'),
           v=c('P','S','E','I','U'),
           r=1:5)
)
# data.table(c=c('region','region','region','region','region','region','region','region','region'),
#            k=c('US','North America','Brazil','Africa','Asia','EME','LAS','LAN','Canada'),
#            v=c('North America','North America','Brazil','Africa','Asia','EME','LAS','LAN','North America')
#            )


trait_dt <- rbind(data.table(
  crop=c('Cotton','Cotton','Cotton'),
  questioncode=c('LP','LYLD_BE','SDCYLD_BE')
),
data.table(
  crop=c('OSR-Canola','OSR-Canola','OSR-Canola'),
  questioncode=c('MST_BE','TWT','GYLD_BE')
),
data.table(
  crop=c('Wheat','Wheat','Wheat'),
  # questioncode=c('MST_SA','TWT_SA','GYLD_SA')
  questioncode=c('MST','TWT_BE','GYLD_BE')

)
)