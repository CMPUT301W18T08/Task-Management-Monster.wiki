package com.example.yangwenhan.project;

import java.util.ArrayList;

import io.searchbox.annotations.JestId;

/**
 * Created by yangwenhan on 2018/2/25.
 */

public class Task {

    @JestId
    private int taskId;
    private String requesterName;
    private String status;
    private String description;
    private ArrayList<Bid> bids = new ArrayList<Bid>();


    public Task(){}

    public Task(int taskId, String requesterName, String status, String description){

        this.taskId = taskId;
        this.requesterName = requesterName;
        this.status = status;
        this.description = description;
        bids = new ArrayList<>();
    }

    public int getTaskId(){
        return taskId;
    }

    public String getRequesterName(){
        return requesterName;
    }

    public String getStatus(){
        return status;
    }

    public void setStatus(String status){
        this.status = status;
    }

    public String getDescription(){
        return description;
    }

    public void setDescription(String description){
        this.description = description;
    }

    public ArrayList<Bid> getBids(){
        return bids;
    }

    public void setBids(ArrayList<Bid> bids){
        this.bids = bids;
    }

    public String toString(){
        return "Requester: "+requesterName+" "+"Status: "+status;
    }
}
