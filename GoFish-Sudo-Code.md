                while(game not end){
                    //step1: rotated thru every player
                             turn(currentPlayer);
                    //step2: switch to next player
                             currentP = nextP
                }
                turn(){
                    step0:  check for 4 of a kind 
                            (check if current player ran out of card, than terminate)
                    step1:  choose a face to ask
                    step2:  if(ask success)
                            { get card with another turn }
                            else(ask fail)
                            {
                                goFish/deal a card to player
                                if(card had same face asked)
                                  { player get a turn }
                                else if (check4){
                                    dump card
                                    player get a turn
                                }
                            }
                      }