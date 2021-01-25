   
 
    CI_=st.t.interval(0.95, len(temp)-1, loc=np.mean(temp[metric]), scale=st.sem(temp[metric]))
    
    if CI == 'yes' or 'Yes' or 'y'or 'Y': 
      plt.plot(temp['PlotIndex'], [CI_]* NumX, '--', color = 'blue', linewidth = 2, label = metric) 
         