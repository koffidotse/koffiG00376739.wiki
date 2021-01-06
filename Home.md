Welcome to the koffiG00376739 wiki!
On my Game Project

Introduction
Game project application is made using react app. This project is create to give the user
 to play upload, update and delete even edit some movies depends on His taste. 

What the Game is made off
This game is a combination of databases MongoDB connection, with a BackeEnd framework;NodeJs
FrontEnd framework; ReactJs and a webserver that is Express.

This show how on the game Items, we can check for game id,delete, edit game,look for the genre 
of game to play. This is combine of function put togheter to make this app works perfectly for 
the benefice of the users.

I just put on some of the functions and methods used for the perfect rolling of this app.
 

import React, { Component } from 'react';
import axios from 'axios';
import PropTypes from "prop-types";
import { Card , Button } from 'react-bootstrap';
import EditGame from "../editGame/editGame";
import defaultImage from "../../assest/images/ps4.jpeg";
import "./style.css";

class GameItem extends Component {

    constructor() {
        super();
        this.DeleteGame = this.DeleteGame.bind(this);
        this.editGame = this.editGame.bind(this);
        this.handleClose = this.handleClose.bind(this);
        this.handleUpdate = this.handleUpdate.bind(this);

        this.state = {
            editModalVisible: false
        }
    }
     ** This methods will help if want to do delete a game
     ** API call to delete a game
    DeleteGame(e) {
        e.preventDefault();
        axios.delete(`http://localhost:4000/api/games/${this.props.game._id}`)
        .then(()=>{
            this.props.ReloadData();
        })
        .catch((err)=>{
            console.log(err);
        });
    }

    **display the popup by setting the state variables
    editGame() {
        this.setState({
            editModalVisible: true
        });
    }

    ** close the popup by setting the state variable
    handleClose() {
        this.setState({
            editModalVisible: false
        });
    }

    **API call to update the game data and showing on the local host api
    handleUpdate(gameData) {
        axios.put(`http://localhost:4000/api/updateGame`, gameData)
        .then(()=>{
            this.props.ReloadData();
            this.handleClose();
        })
        .catch((err)=>{
            console.log(err);
        });
    }

    render() {
        return (
            <>
                <div className="gameItemContainer">
                    <Card>
                        <Card.Header>{this.props.game.Title}</Card.Header>
                        <Card.Body>
                            <blockquote className="blockquote mb-0">
                                <img
                                    src={this.props.game.Poster || defaultImage}
                                    width="150"
                                    height="200"
                                    alt=""
                                />
                                {
                                    this.props.game &&
                                    this.props.game.Comments ?
                                    <Card.Text className="comments">
                                        {this.props.game.Comments}
                                    </Card.Text> : null
                                }
                                <footer className="blockquote-footer">
                                    Year : {this.props.game.Year}
                                </footer>
                                <footer className="blockquote-footer">
                                    Genres : {this.props.game.Genres}
                                </footer>
                            </blockquote>
                        </Card.Body>
                        {
                            ***Here is to check for game id
                            *** if present then add EDIT and DELETE button
                            ***Else Null will be returned
                            this.props.game._id ?
                            <>
                                <Button variant="primary" onClick={this.editGame}>
                                    Edit
                                </Button>
                                <br />
                                <Button variant="danger" onClick={this.DeleteGame}>
                                    Delete
                                </Button>
                            </> : null
                        }
                        
                    </Card>
                </div>
                {
                    // check for edit modal is visible
                    this.state.editModalVisible &&
                    <EditGame
                        game={this.props.game}
                        handleClose={this.handleClose}
                        handleUpdate={this.handleUpdate}
                    />
                }
            </>
        );
    }
}

GameItem.propTypes = {
    game: PropTypes.object,
    ReloadData: PropTypes.func
}

GameItem.defaultProps = {
    ReloadData: () => {}
};

export default GameItem;

  *** Update button click
  *** Passing the data to parent component
  handleUpdateButton() {
    this.props.handleUpdate({
      _id: this.props.game._id,
      Title: this.state.Title,
      Year: this.state.Year,
      Genres: this.state.Genres
    })
  }

  *** Handle change game title
  onChangeTitle(e) {
    this.setState({
        Title: e.target.value
    });
  }


	User can perform some actions like EDIT and DELETE a movie.
	EDIT action will help the user to alter the movie information in the database.
	DELETE action will allow the user to delete the movie from the database.

        ON the Create:
	User can add new movie to the MongoDB database.Before adding a new movie , 
        user needs to provide few information such as the movie title, the year the made was produce and poster.
        
        If a user sucessful edit or upate evrything will run smothly but in other hands a display message will 
        alert him off error.
          
	
	



